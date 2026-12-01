# Cross-Product Sync Architecture: Accounting ↔ Inventory ↔ POS

> **Context:** Currently in `workspace-by-crown`, a tenant (e.g., `gokutraders`) can purchase and activate multiple products (`ACCOUNTING`, `INVENTORY`, `POS`, `LEADS`). While **POS ↔ Inventory** already connects via `PosSettings.mode = LINKED` and `InventoryPublicService`, **Accounting (`acc_*`) is completely isolated** from both Inventory (`inv_*`) and POS (`pos_*`).
>
> This document outlines the end-to-end conceptual design, UX/field unification, technical contracts, double-entry journal workflows, flowcharts, and phased rollout plan to synchronize **Accounting, Inventory, and POS** cleanly without breaking tenants who subscribe to only one product.

---

## 1. Current State vs. Target Reality

### What Happens Today (Silo Problem)
When a tenant buys all 3 products (`ACCOUNTING + INVENTORY + POS`):
1. **Duplicate Item Catalogs:** `inv_items` (Inventory + Linked POS) and `acc_items` (Accounting) are separate tables. Creating `"Iphone 18 Pro Max"` in Inventory does **not** make it available in Accounting Sales Invoices or Purchase Bills — the user has to re-enter items in Accounting.
2. **Duplicate Stock & Costing Engines:** Accounting still runs its own lightweight `acc_stock_movements` (`weighted average`), while Inventory runs the authoritative `inv_stock_ledger` (`FIFO` or `WEIGHTED_AVERAGE` + `Batch`/`Serial` + multi-warehouse). If used together, two stock balances drift out of sync immediately.
3. **No Financial Posting from Operations:**
   - Receiving stock in Inventory (`GRN`), adjusting damage (`ADJ`), or selling stock in POS (`PosSale`) creates **zero** accounting entries in `acc_journal_entries`.
   - `Balance Sheet → Inventory (1200)`, `P&L → Cost of Goods Sold (5200)`, `Output/Input VAT (2200/1300)`, `Accounts Payable (2100)`, and `Accounts Receivable (1100)` remain blank or wrong unless manually re-typed into Accounting.
4. **Disconnected Parties & Credit Balances:** `InvSupplier`, `PosCustomer`, and `AccParty` do not share IDs. Customer credit (`PosCustomer.creditBalance`) in POS never shows up in Accounting Receivables Ageing.
5. **Split VAT / CBMS Registers:** POS tax invoices (`pos_sales`) and Accounting tax invoices (`acc_documents`) live separately instead of feeding a unified VAT Return and IRD CBMS submission queue.
6. **Item Form Field Friction:** Inventory shows ~20+ flat fields all at once, while Accounting has a clean compact modal (`type`, `incomeAccountId`, `trackStock`), and Linked POS drops POS ergonomics (`isFavorite`, `openPrice`).

---

## 2. Core Architectural Principle: Modular Entitlement Matrix

Because Crown sells each product independently (`ProductKey`: `LEADS`, `ACCOUNTING`, `INVENTORY`, `POS`), we **must never delete** standalone workflows. Instead, each module runs in `STANDALONE` or `LINKED` mode based on active subscriptions (`hasEntitlement`) + explicit workspace linking:

| Tenant Subscription | Item & Stock Owner | Customer / Supplier Owner | Financial Ledger Owner | Integration Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Accounting only** | `AccItem` + `AccStockMovement` | `AccParty` | `PostingService` (`acc_*`) | Existing standalone Accounting (unchanged) |
| **Inventory only** | `InvItem` + `InvStockLedger` | `InvSupplier` | None | Existing standalone Inventory (unchanged) |
| **POS only** | `PosItem` + `PosStockCounter` | `PosCustomer` | None | Existing `PosMode = STANDALONE` (unchanged) |
| **Inventory + POS** *(already built)* | `InvItem` + `InvStockLedger` | `InvSupplier` / `PosCustomer` | None | `PosMode = LINKED` via `InventoryPublicService` |
| **Accounting + Inventory** | `InvItem` + `InvStockLedger` (`AccStockMovement` disabled) | `AccParty` linked to `InvSupplier` | `AccountingPublicService` | Invoice/Bill/GRN/Adjustment/COGS sync between `inv_*` & `acc_*` |
| **Accounting + POS** | `PosItem` + `PosStockCounter` | `AccParty` linked to `PosCustomer` | `AccountingPublicService` | POS Shift Z-Report / Tax Invoices / Credit / VAT sync directly to `acc_*` |
| **All 3 (`ACC + INV + POS`)** *(e.g. `gokutraders`)* | **`InvItem` + `InvStockLedger` (Single Source of Truth)** | **`AccParty` (Financial AR/AP) + Linked Ext (`InvSupplier`, `PosCustomer`)** | **`PostingService` (`acc_*`)** | **Full Unified ERP:** POS → Inventory (real-time stock & cost) → Accounting (GL, COGS, VAT, AP/AR, CBMS) |

### High-Level System Communication Architecture

```mermaid
flowchart TB
    subgraph UI["Tenant Frontend (Next.js App)"]
        ACC_UI["Accounting UI"]
        INV_UI["Inventory UI"]
        POS_UI["POS Till & Backoffice UI"]
    end

    subgraph ENT["Entitlement & Link Registry"]
        CFG["Workspace Link Settings\naccSettings.inventoryLinked\nposSettings.mode & accountingLinked"]
    end

    subgraph BOUNDARY["Strict In-Process Public Contracts (No Cross-Table Direct Reads)"]
        INV_PUB["InventoryPublicService\ncatalogSnapshot, availability, postSale,\npostPurchaseReceipt, postAdjustment, postReturn"]
        ACC_PUB["AccountingPublicService\npostJournal, reverseBySource,\nensureParty, recordPosTaxInvoice, getGlHealth"]
    end

    subgraph ENGINES["Domain Cores (PostgreSQL + Prisma)"]
        INV_CORE["Inventory Engine\ninv_items, inv_stock_ledger,\ninv_stock_balances, FIFO/Weighted"]
        POS_CORE["POS Engine\npos_sales, pos_shifts,\npos_customers, promotions"]
        ACC_CORE["Accounting Engine\nPostingService, acc_journal_entries,\nacc_documents, acc_cbms_sync_log"]
    end

    subgraph RETRY["Resilience Layer"]
        OUTBOX["Sync Outbox / Status Flags\nPENDING -> POSTED / FAILED\nManual Retry & Reconciliation"]
    end

    UI --> ENT
    POS_CORE -->|"Real-time Stock & Cost"| INV_PUB
    ACC_CORE -->|"When inventoryLinked=true"| INV_PUB
    INV_PUB --> INV_CORE

    INV_CORE -->|"GRN, Adjustments, Shrinkage, SO Delivery"| ACC_PUB
    POS_CORE -->|"Shift Z-Report, Credit AR, Tax Invoices"| ACC_PUB
    ACC_PUB --> ACC_CORE

    ACC_PUB -.->|"If Period Locked or Mapping Missing"| OUTBOX
    OUTBOX -.->|"Retry after Accountant unlocks period"| ACC_PUB
```

---

## 3. Part A: Item Catalog & Form Field Unification (Solving Sync + Field Bloat)

### 3.1 Field Comparison Across All 3 Products

| Concept | Inventory (`InvItem`) | Accounting (`AccItem`) | POS (`PosItem` / Linked) | Recommended Sync Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Name, SKU/Code, Primary Barcode** | `name`, `sku`, `barcodes[]` (max 10) | `name`, `code`, `barcode` | `name`, `sku`, `barcode` | **Master in `InvItem`**, read in Accounting & POS when linked |
| **Type (Goods vs Service)** | *Missing* (all are goods) | `type`: `GOODS` \| `SERVICE` | *No explicit flag* (`trackStock=false` used for services) | Keep `SERVICE` items in Accounting (or add `itemType: GOODS \| SERVICE` on `InvItem` skipping stock engine for `SERVICE`) |
| **Category & Base Unit** | `InvCategory` (hierarchical tree), `InvUom` | `AccItemCategory` (flat), `AccUnit` | `PosCategory` (with chip color) | Sync via `InventoryPublicService`; map Category → optional POS chip color in POS pref |
| **Prices & Tax** | `sellingPrice`, `purchasePrice`, `taxCategory`, `InvItemPrice` (price lists) | `salePrice`, `purchasePrice`, `vatCategory`, `taxRateId` | `price`, `costPrice`, `taxCategory` | Master prices & `vatCategory` in `InvItem`; `InvItemPrice` optionally exposed for wholesale B2B & POS customer tiers |
| **Tracking & Stock** | `trackingType` (`NONE`/`BATCH`/`SERIAL`), `hasExpiry`, warehouses | `trackStock` (boolean), `openingQty`, `openingValue`, `AccStockMovement` | `trackStock`, `PosStockCounter` | **When Inventory is linked:** disable `AccItem.trackStock` & `AccStockMovement`; Inventory `InvStockLedger` is the only stock ledger |
| **GL Account Mapping** | *Missing* | `incomeAccountId`, `expenseAccountId`, `taxRateId` | *Missing* | **Keep on Accounting Link / Extension** (defaults to `4100 Sales`, `5200 COGS`, `1200 Inventory` from `accountMap` unless overridden per item/category) |
| **POS Ergonomics** | *Missing* | *Missing* | `openPrice`, `isFavorite`, `lowStockAt` | Store in `pos_linked_item_prefs (tenantId, inventoryItemId, isFavorite, openPrice, sortOrder)` so Linked mode keeps POS features |
| **Logistics / Reorder** | `reorderPoint`, `minStock`, `maxStock`, `leadTimeDays`, `weightKg`, `InvUomConversion` | `reorderLevel` | `lowStockAt` | Owned exclusively by Inventory; kept out of basic creation flow |

### 3.2 How the Unified Item Architecture Works

Instead of copying rows blindly between `inv_items` and `acc_items` (which creates bidirectional update conflicts), apply the **Same Pattern POS Uses**, extended cleanly to Accounting:

1. **When `Inventory` + `Accounting` are Linked (`accSettings.inventoryLinked = true`):**
   - `InvItem` becomes the **single catalog for physical Goods**.
   - **Option 1 (Cleanest — Link Table / Direct FK on `AccDocumentLine`):** Allow `AccDocumentLine` to reference EITHER `accItemId` (for Accounting `SERVICE` items or standalone mode) OR `inventoryItemId` (via `InventoryPublicService.catalogSnapshot` / lookup), **plus** store optional Accounting GL overrides (`inventoryItemId` nullable unique on a lightweight `AccItemInventoryLink` table holding `incomeAccountId`, `expenseAccountId`, `taxRateId`).
   - **Result:** Any item created in Inventory appears **immediately** in Accounting Sales Invoices / Purchase Bills / Reports with **zero duplication**.
   - Meanwhile, Accounting's Item Creation modal (`ItemDialogContent`) switches behavior when linked:
     - Adding `Goods` routes through `InventoryPublicService.createQuickItem(...)` (creating it in `InvItem` + Accounting GL link!).
     - Adding `Service` (e.g., `"Delivery Charge"`, `"Repair Service"`) still creates a lightweight `AccItem(type = SERVICE)` in Accounting!
   - Accounting's `"Track stock"` switch & `AccStockMovement` table are **frozen/hidden** when linked to Inventory so users cannot accidentally create conflicting stock movements.

### 3.3 Fixing the "Too Many Fields" Item Form UX

Both Accounting and Inventory users benefit from **Progressive Disclosure** (splitting required fields from optional enterprise settings):

```mermaid
flowchart TD
    ADD["User clicks Add Item\nin Inventory, POS, or Accounting"] --> CHECK{"Is Inventory\nLinked?"}
    CHECK -->|"No (Standalone Acc)"| ACC_FORM["Accounting Item Modal\nGoods or Service + lightweight stock"]
    CHECK -->|"No (Standalone POS)"| POS_FORM["POS Item Modal\nSimple till item"]
    CHECK -->|"Yes (Master = Inventory)"| UNIFIED["Unified Inventory Item Modal\n3 Progressive Tabs"]

    UNIFIED --> T1["Tab 1: Essentials - Default Open\n1. Item Name *\n2. Category + and Brand +\n3. Base Unit * + Selling Price + Purchase Price\n4. VAT * and SKU Auto if blank + Primary Barcode\n5. Track Stock: None / Batch / Serial\n6. Opening Stock & Location\n   - None: Qty input\n   - Batch: Batch No + Expiry + Qty\n   - Serial: Serial/IMEI scan list + Qty"]
    UNIFIED --> T2["Tab 2: Purchasing & Replenishment - Optional\nReorder Point, Min/Max Stock,\nLead Time, Weight, Can Be Sold/Bought"]
    UNIFIED --> T3["Tab 3: Multi-Unit, Prices & Product Links - Optional\nBox/Dozen Conversions, Extra Barcodes,\nPrice Lists, GL Income/Expense Overrides,\nPOS Favorite & Open Price toggles"]

    T1 --> SAVE["Saves to inv_items + inv_stock_ledger\nInstantly live in Inventory, POS, and Accounting Invoices"]
```

**Why this fixes both UX problems together:**
- Everyday item creation only asks for **6–8 intuitive fields** (just like Accounting's current clean modal!).
- `Purchase Order / Receipt / Adjustment / Min-Max / Conversions / GL Account Overrides` stay cleanly tucked in Tabs 2 & 3 when needed.
- Changing **Track stock** to `SERIAL` or `BATCH` no longer hides opening stock — it dynamically reveals inline serial/batch fields or offers a direct post-save button!

---

## 4. Part B: Parties Sync (Customers & Suppliers)

| Entity | Owns Operational Data | Owns Financial Ledger | Link Mechanism |
| :--- | :--- | :--- | :--- |
| **Suppliers** | `InvSupplier` (POs, delivery terms, `leadTimeDays`, supplier SKUs & `lastPrice`) | `AccParty (SUPPLIER/BOTH)` (AP balance, Purchase Bills, Debit Notes, TDS, Ageing, Payments) | Add nullable `accPartyId` on `InvSupplier` (`@unique` per tenant). Creating/editing supplier in Inventory when Accounting is linked auto-upserts `AccParty`; Link Wizard matches existing rows by `panNumber` → `phone` → `name`. |
| **B2B Customers** | `InvSalesOrder` / `AccParty` | `AccParty (CUSTOMER/BOTH)` (AR balance, Invoices, Credit Notes, Receipts, Ageing) | Direct `AccParty` used on Sales Orders & Invoices. |
| **Retail POS Customers** | `PosCustomer` (`loyaltyPoints`, `storeCredit`, `creditLimit`) | `AccParty (CUSTOMER/BOTH)` (only when taking **Credit** or requiring **Tax Invoice w/ PAN**) | Add nullable `accPartyId` on `PosCustomer`. Walk-in loyalty-only buyers stay lightweight in POS (`accPartyId = null`); the moment a POS customer gets a `panNumber`, a `TAX` invoice, or a **Credit Sale (`due > 0`)**, sync creates/links an `AccParty` so **POS Credit Dues = Accounting Accounts Receivable (AR)**! |

> **Critical Credit Rule:** When `Accounting` + `POS` are linked, receiving a credit payment (`AccPayment` `RECEIPT` for that customer in Accounting, OR paying down balance at the POS till) must update the **same** AR ledger — otherwise POS thinks the customer still owes Rs. 5,000 after they already paid by bank transfer in Accounting!
> - **Design Choice:** In linked mode, POS customer credit payment at the till posts an `AccPayment` (`RECEIPT`) via `AccountingPublicService`, and `PosCustomer.creditBalance` becomes a cached view (or queried live) of `AccParty`'s AR balance!

---

## 5. Part C: End-to-End Business Workflows & Double-Entry Flows

### 5.1 Procurement Flow: PO → GRN → Purchase Bill → Vendor Payment & Returns

In real ERPs, **Goods Receipt (stock arrival)** and **Supplier Bill (financial invoice)** often happen at different times (or partial deliveries happen across 3 trucks for 1 monthly bill). Therefore, use a **GRN Clearing (`Goods Received Not Invoiced` — Liability account, e.g. `2150`)** bridge account:

```mermaid
sequenceDiagram
    autonumber
    participant Buyer as Inventory Purchasing
    participant Stock as inv_stock_ledger & Costing
    participant GL as Accounting PostingService
    participant Accountant as Accounting Bills & AP

    Buyer->>Stock: 1. Create PO (Draft -> Approved -> Sent)
    Note over GL: PO makes NO ledger entry and NO stock entry

    Buyer->>Stock: 2. Receive Goods (GRN-0001 + Landed Freight Cost)
    Stock-->>Stock: +Qty in inv_stock_balances, FIFO layer or Weighted Avg updated
    Stock->>GL: AccountingPublicService.postGrn(...)
    GL-->>GL: Dr Inventory (1200) = Landed Value\nCr GRN Clearing (2150) = Goods Value\nCr Freight/Unbilled Charges (if any)

    Accountant->>Accountant: 3. Create Purchase Bill from GRN-0001 (adds Input VAT 13%)
    Note over Accountant: No duplicate stock-in! Matched via grnIds
    Accountant->>GL: Post PURCHASE_BILL
    GL-->>GL: Dr GRN Clearing (2150) + Dr Price Variance (if bill cost differs)\nDr Input VAT (1300)\nCr Accounts Payable (2100) [party = AccParty]

    Accountant->>GL: 4. Pay Supplier (Bank / Cash / Cheque / TDS)
    GL-->>GL: Dr Accounts Payable (2100) [party]\nCr Bank / Cash + Cr TDS Payable (2220)

    opt Return Defective Goods to Supplier
        Buyer->>Stock: Vendor Return (VRT) -> -Qty from inv_stock_ledger
        Accountant->>GL: Debit Note -> Dr AP (2100) / Cr Inventory (1200) + Input VAT (1300)
    end
```

**Simple SME Shortcut (Bill-First in Accounting):**
If a small tenant skips Inventory GRNs and records a `PURCHASE_BILL` directly inside Accounting:
- Accounting checks `accSettings.inventoryLinked === true`.
- Instead of writing to `acc_stock_movements`, it calls `InventoryPublicService.postPurchaseReceipt(...)` for tracked/goods lines inside the transaction, directly posting `Dr Inventory (1200) + Input VAT / Cr Accounts Payable (2100)`!

---

### 5.2 B2B Sales Flow: Sales Order / Delivery Challan ↔ Sales Invoice & COGS

Supporting **both** warehouse-led B2B fulfillment and direct invoice-led billing:

```mermaid
sequenceDiagram
    autonumber
    participant Staff as Sales / Warehouse
    participant Inv as Inventory Engine
    participant Acc as Accounting Engine

    alt Path A - Direct Invoice in Accounting for Fast B2B
        Staff->>Acc: Post SALES_INVOICE with Inventory items
        Acc->>Inv: InventoryPublicService.postInvoiceIssue
        Inv-->>Inv: Deduct FIFO or Weighted stock + Pick FEFO batch/serial
        Inv-->>Acc: Return exact unitCost and totalCOGS
        Acc-->>Acc: Entry 1: Dr AR 1100 / Cr Sales 4100 + Output VAT 2200\nEntry 2: Dr COGS 5200 / Cr Inventory 1200
    else Path B - Warehouse-First SO to Reserve to Delivery to Invoice
        Staff->>Inv: Confirm InvSalesOrder -> Reserve available stock
        Staff->>Inv: Create Delivery Note -> Issues stock at FIFO/Avg cost
        Inv->>Acc: Post Delivery Clearing: Dr Goods Delivered Not Billed 1150 / Cr Inventory 1200
        Staff->>Acc: Convert Delivery Note -> SALES_INVOICE
        Acc-->>Acc: Dr AR 1100 / Cr Sales 4100 + Output VAT 2200\nDr COGS 5200 / Cr Goods Delivered Not Billed 1150
    end
```

- **Credit Notes (`CREDIT_NOTE` in Accounting):** Calls `InventoryPublicService.postSaleReturn(...)`, returns items to `inv_stock_ledger` at their original issue cost layer, and reverses both AR/Sales/VAT and COGS/Inventory cleanly.

---

### 5.3 Retail POS Flow: Checkout → Inventory → Shift Z-Report → Accounting & CBMS

#### Key Architectural Decision: **Shift-Summary GL Posting vs Per-Sale GL Posting**
Never post 500 separate petty cash journal vouchers per day into the General Ledger for Rs. 50 walk-in POS receipts — that bloats trial balances and makes bank reconciliation painful. Instead, use the **Hybrid Industry-Standard Model** (used by Odoo POS, Square, Shopify POS):

1. **Real-Time Stock & Costing (Per Sale):** Already built (`POS → InventoryPublicService.postSale`). Keeps stock counts exact across outlets & B2B channels and stamps true FIFO/Weighted `unitCost` onto `PosSaleLine`.
2. **Per-Tax-Invoice Statutory Sync (Tax Invoices & Credit Sales):**
   - Walk-in **Abbreviated Invoices** (`invoiceType = ABBREVIATED`) stay in `pos_sales` and roll up into **Shift Summary** + consolidated Daily VAT Sales Register.
   - B2B **Tax Invoices** (`invoiceType = TAX`, e.g., customer PAN provided or above `abbreviatedLimit`) sync to a shared **CBMS Queue** and optionally create/link a read-only `AccDocument(SALES_INVOICE, status = PAID | PARTIALLY_PAID)` so VAT Annexes and Party Statements are complete.
3. **Shift-Close Z-Report Journal (1 Balanced Voucher per Closed Shift + Tender Clearing):**

```mermaid
flowchart TD
    SALE["1. POS Sale Completed\nCash, eSewa, Khalti, Card, Gift Card,\nLoyalty, Credit Balance Due"] --> INV_SYNC["2. Real-Time Inventory Sync\nInventoryPublicService.postSale\nDeducts stock & saves PosSaleLine.unitCost"]
    INV_SYNC --> SHIFT["3. Cashier Closes Shift\nBlind Count + Cash Drops + Variance"]
    SHIFT --> GL_POST["4. AccountingPublicService.postShiftSummary\nPosts 1 Balanced JV-XXXXXX per Shift"]

    GL_POST --> DR_SIDE["DEBITS\n- Cash in Hand / Till Account: Net Cash\n- Card Bank Clearing: Card Totals\n- eSewa / Khalti / FonePay Clearing: Wallet Totals\n- Accounts Receivable 1100 per AccParty: Credit Sales\n- Gift Card / Store Credit Liability: Redeemed Amt\n- Cash Short/Over Expense: If Counted < Expected"]

    GL_POST --> CR_SIDE["CREDITS\n- Sales Revenue 4100: Net Taxable + Exempt Sales\n- Output VAT 2200: Collected VAT\n- Gift Card / Store Credit Liability: Sold/Refunded\n- Cash Short/Over Expense: If Counted > Expected\n- Round Off 49xx/5xxx: Net Rounding"]

    GL_POST --> COGS_PAIR["COGS & INVENTORY PAIR\nDr Cost of Goods Sold 5200 = Sum of unitCost x qty\nCr Inventory Asset 1200 = Sum of unitCost x qty"]

    SHIFT -->|"Cash Safe Drop / Bank Deposit"| TRANSFER["Optional Auto AccTransfer\nCash Till -> Bank Account 1020\nReady for Statement Reconciliation"]
```

**Why Tender Clearing Accounts Matter in Real Accounting:**
When a customer pays Rs. 10,000 via **FonePay / Card / eSewa**, the money hits your bank/wallet **tomorrow (T+1)** minus merchant commission/MDR.
- Shift Close posts `Dr eSewa / Bank Clearing` (Asset).
- When the settlement arrives in Bank Statement Import (`AccBankTransaction`), accountant matches it: `Dr Bank Account (1020) + Dr Merchant Fees Expense / Cr eSewa Clearing`!

---

### 5.4 Stock Adjustments, Counts, Transfers & Opening Balances (`inv_*` → `acc_*`)

| Inventory Event | Inventory Ledger (`inv_stock_ledger`) | Automatic Accounting Journal (`acc_journal_entries`) | Notes |
| :--- | :--- | :--- | :--- |
| **Item Opening Stock** | `OPENING_BALANCE` (`+qty`, `unitCost`) | `Dr Inventory (1200)` / `Cr Retained Earnings (3900)` | Matches Accounting's existing opening rule (`items.service.ts:174`) |
| **Adjustment Minus** (`DAMAGE`, `EXPIRED`, `LOSS`, `THEFT`, `COUNT` shrinkage) | `ADJUSTMENT_MINUS` (`-qty`, valued at FIFO/Avg) | `Dr Stock Adjustment (5300)` / `Cr Inventory (1200)` | Only after Adjustment/Count is `POSTED` (respects approval threshold) |
| **Adjustment Plus** (`FOUND`, `CORRECTION`, `COUNT` overage) | `ADJUSTMENT_PLUS` (`+qty`, `unitCost`) | `Dr Inventory (1200)` / `Cr Stock Adjustment (5300)` | Requires `unitCost` input in UI when adding stock so GL value stays accurate |
| **Warehouse Transfer** | `TRANSFER_OUT` → `TRANSFER_IN` | **No net GL entry** (Asset moves within `1200 Inventory`); if `lostQty > 0` in transit → `Dr Stock Adjustment (5300)` / `Cr Inventory (1200)` | Keeps Valuation & GL `1200` aligned even when goods are lost on the truck |

---

## 6. Part D: Account Map, Failure Handling & Reconciliation

### 6.1 Extended Account Map Keys (`acc_settings.accountMap`)
Currently `chart-of-accounts.ts` seeds `cash`, `bank`, `receivables`, `inventory`, `inputVat`, `tdsReceivable`, `payables`, `outputVat`, `vatPayable`, `tdsPayable`, `capital`, `drawings`, `retainedEarnings`, `sales`, `serviceIncome`, `otherIncome`, `purchases`, `cogs`, `roundOff`, `stockAdjustment`.

To sync Inventory + POS cleanly, add these configurable optional mapping keys (auto-created with sensible defaults during Link Wizard):
- `grnClearing` (Liability, e.g., `2150 Goods Received Not Billed`)
- `deliveryClearing` (Asset, e.g., `1150 Goods Delivered Not Billed` — only if B2B Delivery Challan → Invoice flow is used)
- `giftCardLiability` (Liability, e.g., `2410 Gift Cards & Store Credit`)
- `cashShortOver` (Expense/Income, e.g., `6950 POS Cash Short/Over`)
- **Payment Method → Account Mapping Table (`pos_accounting_method_map`):** Maps each POS payment code (`cash` → `1010 Cash in Hand`, `card` → `Bank/Card Clearing`, `esewa` → `AccBankAccount(ESEWA)`, `khalti` → `AccBankAccount(KHALTI)`, `fonepay` → `AccBankAccount(FONEPAY)`, `bank_transfer` → `1020 Bank`, `credit` → `1100 Accounts Receivable`, etc.).

### 6.2 Handling Period Locks, Unlinked Setup & Failures (`Sync Outbox` State Machine)

**Rule #1: Operational velocity must NEVER stop because of Accounting configuration.**
If the accountant locked Shrawan month (`AccPeriod.status = LOCKED`) and a cashier closes a POS shift or receives an Inventory GRN on Shrawan 32, or forgot to map `esewa`:

```mermaid
stateDiagram-v2
    [*] --> PENDING: Inventory GRN/Adj or POS Shift Closed
    PENDING --> POSTED: AccountingPublicService.postJournal succeeds inside tx or immediately after
    PENDING --> FAILED: AccPeriod LOCKED or Account Map incomplete
    FAILED --> POSTED: Accountant fixes period/mapping and clicks Retry Post
    POSTED --> REVERSED: Source Document Voided / Returned / Cancelled
```

- Every bridgeable document (`InvGoodsReceipt`, `InvAdjustment`, `InvVendorReturn`, `PosShift`, `PosSale` tax/credit) carries `accountingSync: NOT_APPLICABLE | PENDING | POSTED | FAILED`, `journalEntryId`, and `accountingSyncNote`.
- Accounting UI shows a **Sync Health / Pending Queue** badge so the accountant sees any failed postings and posts them with one click once fixed.

### 6.3 Reconciliation Safety Net (`Inventory Valuation vs GL Inventory 1200`)
Include a built-in **Stock vs Ledger Reconciliation Report**:
- Left side: `SUM(inv_stock_balances.value)` + in-transit transfer values = **Physical Inventory Valuation**
- Right side: Ledger balance of GL Account `1200 Inventory` (`SUM(debit - credit)` in `acc_journal_lines`)
- Shows **Rs. 0.00 Variance** when healthy, or pinpoints any unposted `FAILED` GRN/Shift/Adjustment or manual JV directly touching `1200`.

### 6.4 Onboarding Link Wizard (For Existing Tenants Like `gokutraders`)
When a tenant who already used the apps separately clicks **"Connect Accounting + Inventory + POS"**:
1. **Preflight Check:** Verify active entitlements (`hasEntitlement`), open current Nepali Fiscal Year in Accounting, and verify required accounts in `accountMap`.
2. **Catalog Match Dry-Run:**
   - Match `AccItem ↔ InvItem` by `barcode → code/SKU → case-insensitive name` (just like `pos/link.service.ts`).
   - Show unlinked items on either side: promote Inventory-only items to Accounting (defaulting `incomeAccountId = sales`, `expenseAccountId = cogs`), import Accounting-only `GOODS` into Inventory (keeping `SERVICE` items in Accounting).
3. **Party Match Dry-Run:** Match `InvSupplier` & `PosCustomer` to `AccParty` by `panNumber → phone → name`.
4. **Opening Cutover Check:** Compare `SUM(inv_stock_balances.value)` against current `GL Account 1200 Inventory`; if GL `1200` is `0` (like `gokutraders` starting fresh), offer one-click opening stock JV `Dr 1200 / Cr 3900 Retained Earnings` for existing Inventory value!
5. **Payment Method Mapping:** Map POS payment codes (`cash`, `card`, `esewa`, `khalti`, `fonepay`) to Accounting `AccAccount` / `AccBankAccount` rows.

---

## 7. Part E: Suggested Schema Deltas & Phased Roadmap

### Minimal Additive Schema Changes (Zero Breaking Changes)
- **`AccSettings`:** `inventoryLinked Boolean @default(false)`, `posLinked Boolean @default(false)`
- **`AccItemInventoryLink` (new mapping table):** `(tenantId, inventoryItemId @unique, incomeAccountId?, expenseAccountId?, taxRateId?)` + nullable `inventoryItemId` on `AccDocumentLine`
- **`PosLinkedItemPref` (new table):** `(tenantId, inventoryItemId, outletId?, isFavorite, openPrice, color, sortOrder)`
- **Foreign Links (`@unique` per tenant, nullable):**
  - `InvSupplier.accPartyId`
  - `PosCustomer.accPartyId`
- **Sync Tracking Columns (on `InvGoodsReceipt`, `InvAdjustment`, `InvVendorReturn`, `InvDeliveryNote`, `PosShift`, `PosSale`):**
  - `accountingSync`: enum (`NOT_APPLICABLE | PENDING | POSTED | FAILED`)
  - `accountingEntryId`: `String?`
  - `accountingNote`: `String?`
- **POS Payment Account Map (`pos_accounting_method_map`):** `(tenantId, methodCode, accAccountId)`

### Recommended Delivery Phases

| Phase | Scope | Impact for Tenants Like `gokutraders` |
| :--- | :--- | :--- |
| **Phase 1: Unified Catalog, Parties & Item UX** | Refactor Inventory `ItemFormContent` into 3 clean progressive tabs; add `AccItemInventoryLink` & `AccParty` sync (`InvSupplier` + credit `PosCustomer`); add `PosLinkedItemPref` | Single item catalog across all 3 apps; clean 6-8 field basic form; suppliers & credit customers unified |
| **Phase 2: Inventory ↔ Accounting Ledger Bridge** | Build `AccountingPublicService` + `InventoryPublicService` extensions; wire GRN (`1200 / 2150`), Purchase Bills (`3-way match`), Adjustments (`5300 / 1200`), Opening Stock (`1200 / 3900`), and B2B Sales Invoices (`COGS 5200 / 1200`) | Accurate real-time Balance Sheet Inventory Asset, AP, AR, and COGS from FIFO/Weighted stock |
| **Phase 3: POS ↔ Accounting Shift Z-Report, AR & CBMS** | Map POS tenders to `AccAccount`/`AccBankAccount`; post balanced Shift Z-Report JVs; sync POS Credit Sales & Credit Repayments with `AccParty` AR; unify POS Tax Invoices into Accounting VAT Register & CBMS queue | Complete retail-to-books automation; POS cash/wallets/credit/VAT automatically appear in Accounting reports |
| **Phase 4: Link Wizard, Cutover & Reconciliation Dashboard** | Build **Integration Hub** UI (`Inventory + POS + Accounting`), existing-data match dry-run wizard, `FAILED` sync retry queue, and **Inventory Valuation vs GL `1200` Reconciliation** report | Safe onboarding for live tenants + audit-grade verification that stock books and financial books match to the exact paisa |




```mermaid
stateDiagram-v2
    [*] --> GOKU: Inventory GRN/Adj or POS Shift Closed
    GOKU --> PASSED: AccountingPublicService.postJournal succeeds inside tx or immediately after
    GOKU --> TRIED: AccPeriod LOCKED or Account Map incomplete
    TRIED --> PASSED: Accountant fixes period/mapping and clicks Retry Post
    PASSED --> SUCCEED: Source Document Voided / Returned / Cancelled
```
