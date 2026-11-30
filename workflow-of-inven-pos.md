# Summary

State on 2026-11-12. The platform shell is complete; the four products'
internal features are the next phase (see PLAN.md).

## What exists

| Part | Status |
| --- | --- |
| Backend API (`backend/`) | complete for the platform: auth, tenancy, student review, billing, subscriptions, payments, teams, support, FAQs, settings, demo data, worker |
| Marketing (`frontend/apps/marketing`) | complete |
| Console (`frontend/apps/admin`) | complete: every sidebar section from the brief |
| Workspaces + demo (`frontend/apps/tenant`) | complete shell; product pages show demo data in the demo and a "being prepared" screen for real workspaces |
| Shared UI (`frontend/packages/*`) | DataTable, AppShell, charts, forms, dialogs, skeletons |
| Infra (`backend/infra`) | Dockerfiles, compose, nginx |

## How it was verified (development machine)

- `pnpm check` in `frontend/`: ESLint and TypeScript clean in all apps and
  packages. `pnpm build` succeeds for all three apps (partial prerendering).
  The console's standalone server boots and serves signed-in pages.
- Backend `pnpm build` succeeds.
- Browser runs (headless Chrome via puppeteer):
  - Sign-up → OTP → handoff → onboarding → dashboard.
  - Demo add/delete persists after reload; a second visitor sees the
    untouched data.
  - Every console page loads without console errors.
  - Approving a student startup with an expiry date and 3 of 4 products
    creates 3 complimentary subscriptions.
  - Verifying a pending payment activates the subscription.
  - Tenant billing, team, support and notifications pages load without errors.
- `docker compose config` validates. Images were **not** built here (the Docker
  daemon was not running).

## Known gaps

- Lead Management, Accounting, Inventory and POS are built (docs/*/PLAN.md). Not built in Inventory/POS: see "Not built" in docs/inventory/PLAN.md and docs/pos/PLAN.md. Nothing has been click-tested in a browser; deploy needs `pnpm db:deploy` (migration `20261121090000_inventory_pos`) and a demo re-seed.
- ImageKit storage (`core/storage`) is not built; leads have no attachments yet.
- Legal text, online payment gateway, file storage, production SMTP.
- No automated browser test suite in the repo yet.

## Lead Management (2026-11-13)

- Backend: leads, follow-ups (rules R1-R11), dashboard, CSV import/export,
  settings, email outbox (Resend), reminders/digest jobs, SSE realtime
  (Postgres LISTEN/NOTIFY). Tests: `pnpm test` in backend (38 pass).
- Frontend: dashboard, five list pages from one `LeadsListView`, follow-up
  panel/modal, `LeadForm` stepper, detail, settings, realtime hook, bell.
- Verified: backend tests, smoke test, `pnpm check`, `pnpm build`, and the
  BFF end to end (pages 200, JSON, CSV download headers, SSE streaming).
- Not verified: manual click-through in a browser (no browser test suite).

---

## Inventory & POS — Deep Dive, Root Causes & Real-World Comparison (2026-11-30)

This section documents how **Inventory** (`inv_*`) and **POS** (`pos_*`) currently work end-to-end in `workspace-by-crown`, explains specific UX/stock behaviors observed on `gokutraders` (e.g., many form fields and newly created items showing "Out of stock"), compares the implementation against real-world Inventory & POS systems (Odoo, Square, Shopify POS, Vyapar / Nepali retail ERPs), and outlines prioritized recommended changes.

---

### 1. Live Diagnosis & User Questions Answered

#### A. Why does the Inventory "Add item" modal have so many fields?
In `frontend/apps/tenant/src/features/inventory/components/items/item-form.tsx` (`ItemFormContent`), all item fields are rendered inside a single flat scrollable 2-column form (`Modal` `size="lg"`), without tabs, steppers, or an "Advanced" collapsible section.

Out of ~20+ inputs shown, **only 4 fields are actually required** in the form:
1. **Item name** (`name`, required)
2. **Base unit** (`baseUomId`, required — e.g. `pcs`, `kg`, `box`)
3. **VAT / Tax category** (`taxCategory`, required — defaults to `"TAXABLE"`)
4. **Track stock** (`trackingType`, required — defaults to `"NONE"`, options: `NONE` / `BATCH` / `SERIAL`)

Every other field (`sku` [auto-numbered if left empty], `categoryId`, `brandId`, `purchasePrice` [shown when user has `inventory.cost.view`], `sellingPrice`, additional `PriceList` prices, `reorderPoint`, `minStock`, `maxStock`, `leadTimeDays`, `weightKg`, alternate UOM conversions `convUomId` + `convFactor`, `barcodes`, `description`, `isSellable` [default `true`], `isPurchasable` / **"Can be bought"** [default `true`], `hasExpiry` / **"Batches expire"** [default `false`, only shown when `trackingType = BATCH`], and `openingQty` / `openingLocationId`) is optional or pre-filled with a default. Because VAT and Track Stock also default to `"TAXABLE"` and `"NONE"`, only **Name** and **Base unit** strictly require user input, yet showing procurement, logistics, UOM conversion, multi-price list, and tracking controls all at once makes simple item creation feel heavy.

#### B. Why did a newly added item show **"Out of stock"**? (Verified on `gokutraders`)
Verified directly against the live `gokutraders` workspace data (`Iphone 18 Pro Max`, SKU `APPLE-112`):
- **Root Cause 1 — `SERIAL` (and `BATCH`) tracking hides Opening Stock:**
  - When **Track stock** is changed from `NONE` to **`SERIAL`** (serial numbers / IMEIs) or **`BATCH`**, `ItemFormContent` (`item-form.tsx:232`) intentionally hides the **Opening stock** and **Opening stock location** fields (`!item && tracking === "NONE"`).
  - The backend (`items.service.ts:82-86`) also blocks `openingQty > 0` for tracked items with: *"Receive batch or serial items through a goods receipt or an adjustment."*
  - **Why:** In this architecture, `SERIAL` items require one unique serial/IMEI string per unit (`InvSerial`), and `BATCH` items require a batch number (and expiry date if `hasExpiry` is enabled) so the ledger stays auditable unit-by-unit.
  - Because no opening stock movement (`OPENING_BALANCE`) was created, the item was saved into `inv_items` only, with **zero rows** in `inv_stock_balances` and `inv_stock_ledger`. Since `onHand = 0`, `item-presenter.ts` computes `isOutOfStock = true` (`onHand <= 0`), so both Inventory (`Items`, `Item Detail`) and POS (`LINKED` mode register `available: 0`) display **"Out of stock"**.
- **Root Cause 2 — `isPurchasable = false` hides the item from Purchase Orders & Goods Receipts:**
  - On `Iphone 18 Pro Max`, **`isPurchasable` is `false`** (unchecked **"Can be bought"** during creation/edit).
  - Both `PurchaseOrderForm` (`purchase-order-form.tsx:151`) and `ReceiptForm` without a PO (`receipt-form.tsx:177`) filter their `ItemPicker` using `(item) => item.isPurchasable`. Consequently, trying to receive initial stock via **Inventory → Purchasing → Receive goods** will not list this item unless **"Can be bought"** (`isPurchasable`) is re-enabled!
  - *(Note: **Inventory → Stock → Adjustments → New adjustment** does not filter by `isPurchasable`, so serial/batch stock can still be added there using positive quantity + serial list.)*

---

### 2. How Inventory Works (`inv_*`)

Backend lives in `backend/src/products/inventory/`; frontend lives in `frontend/apps/tenant/src/features/inventory/`.

#### 2.1 Core Stock Engine & Integrity Model
- **Strict Engine Boundary (`stock-engine/`):** Services never mutate stock balances directly. Every quantity change goes through `postMovements(tx, actor, requests)` inside a DB transaction.
- **Append-Only Ledger (`inv_stock_ledger`):** Every stock movement (`OPENING_BALANCE`, `RECEIPT`, `ISSUE`, `TRANSFER_OUT`, `TRANSFER_IN`, `ADJUSTMENT_PLUS`, `ADJUSTMENT_MINUS`, `CUSTOMER_RETURN`, `VENDOR_RETURN`, `POS_SALE`, `POS_RETURN`) writes immutable signed rows. Database triggers reject `UPDATE`/`DELETE`.
- **Materialized Summary (`inv_stock_balances`):** Keeps per `(itemId, locationId)` `onHand`, `reserved`, `value` (book value), and `lastCost` in lockstep within the same transaction, guarded by row-level PostgreSQL locks (`SELECT ... FOR UPDATE` in `locks.ts`) to prevent race conditions.
- **Idempotency (`InvIdempotencyKey`):** Goods receipts, adjustments, counts, vendor returns, delivery notes, transfer receipts, and POS syncs accept an `Idempotency-Key` so retries never double-post stock.
- **Decimal Precision:** Prisma `Decimal(18,4)` for quantities/unit costs and `Decimal(18,2)` for money, calculated strictly with `decimal.js` helpers (`core/utils/decimal.ts`).

#### 2.2 Costing & Valuation (`stock-engine/costing.ts`)
- Configured per tenant in **Inventory → Settings** (`WEIGHTED_AVERAGE` or `FIFO`).
- **`costingLocked` safeguard:** Once `inv_stock_ledger` has even 1 row, `costingMethod` is permanently locked (`HAS_MOVEMENTS`) so FIFO cost layers and weighted averages cannot diverge.
- **Weighted Average:** Outbound unit cost = `value / onHand` (with rounding remainder absorbed on the final unit so `onHand = 0` yields `value = 0.00`).
- **FIFO:** Each inbound creates an `InvCostLayer`; outbound consumes oldest `qtyRemaining > 0` layers (`receivedAt ASC`, `id ASC`).
- **Negative Stock Policy (`BLOCK` vs `ALLOW`):** Controlled by `invSettings.negativeStock`. If allowed (or overridden by POS via `allowNegative: true`), uncovered outbound quantities are valued using `state.lastCost` (or `item.purchasePrice` fallback) and flagged `isException: true`.

#### 2.3 Tracking (`NONE`, `BATCH`, `SERIAL`) (`stock-engine/tracking.ts`)
- **`NONE`:** Aggregate qty per location; allows `openingQty` right when creating the item (or via CSV import).
- **`BATCH`:** Requires `batchNo` (and `expiryDate` if `hasExpiry = true`) on every inbound receipt or positive adjustment. Outbound uses **FEFO (First-Expired, First-Out)** sorting by `expiryDate ASC, receivedAt ASC`, skipping expired batches unless `allowExpired: true` (used when writing off `EXPIRED` adjustments).
- **`SERIAL`:** Every unit receives a unique `serialNo` row in `inv_serials` (`IN_STOCK` at `locationId` or `ISSUED`), writing one ledger row per unit (`qty = 1`). When issuing with explicit `serials`, verifies they are `IN_STOCK` at that location; when issued without `serials` (e.g., from POS), automatically picks the oldest `IN_STOCK` serials at that location (`orderBy: { id: "asc" }`).

#### 2.4 Inventory Modules & End-to-End Flows
| Area | Implemented Capabilities | Key Tables / Services |
| :--- | :--- | :--- |
| **Catalog & Masters** | Categories, Brands, Base UOM + alternate Unit Conversions (`InvUomConversion`), Multi-barcodes (up to 10/item), Price Lists (`InvPriceList` / `InvItemPrice`), CSV bulk import | `items.service.ts`, `masters.service.ts`, `item-import.service.ts` |
| **Warehouses & Locations** | Multi-warehouse with typed locations (`STORAGE`, `RECEIVING`, `PICKING`, `QUARANTINE`, `DAMAGED`, `STAGING`, `RETURNS`) & default warehouse/location | `warehouses.service.ts` |
| **Purchasing** | Suppliers + item-supplier `lastPrice` memory; Purchase Orders (`DRAFT → PENDING_APPROVAL → APPROVED → SENT → PARTIALLY_RECEIVED → RECEIVED`); Goods Receipts (`GRN`, PO or ad-hoc, ±10% over-receipt tolerance, freight/duty landed cost spread by `VALUE` or `QTY`, auto-updates item `purchasePrice`); Vendor Returns (`VRT`) | `purchase-orders.service.ts`, `receiving.service.ts`, `vendor-returns.service.ts` |
| **Replenishment** | Calculates `(onHand + onOrder) <= reorderPoint`, computes order qty up to `maxStock` (or `2 × reorderPoint`), groups into one-click draft POs per preferred supplier | `replenishment.service.ts` |
| **Transfers** | 2-step inter-location transfers (`TRF`): Dispatch (`TRANSFER_OUT` → in-transit) → Receive (`TRANSFER_IN`, supports partial arrival + lost-in-transit recording) | `transfers.service.ts` |
| **Adjustments & Counts** | Stock Adjustments (`ADJ`) with reasons (`DAMAGE`, `EXPIRED`, `LOSS`, `THEFT`, `FOUND`, `CORRECTION`, `OTHER`) & value-based manager approval (`approvalThreshold`); Stock Counts (`CNT`: `FULL` or `CYCLE` by category, `blind` option, posts variances as adjustment — `trackingType = "NONE"` items only) | `adjustments.service.ts`, `stock-counts.service.ts` |
| **B2B Sales Orders** | Draft → Confirmed (locks soft reservations via `InvReservation`, `available = onHand - reserved`) → Delivery Notes (issues stock & releases reservation) | `sales-orders.service.ts`, `reservations.ts` |
| **Reports (11)** | `stock-on-hand`, `valuation`, `movements`, `expiry`, `low-stock`, `abc`, `dead-stock`, `purchases`, `supplier-performance`, `shrinkage`, `turnover`; monetary columns auto-stripped unless `inventory.cost.view` | `reports.service.ts` |

---

### 3. How POS Works (`pos_*`)

Backend lives in `backend/src/products/pos/`; frontend lives in `frontend/apps/tenant/src/features/pos/`.

#### 3.1 Operating Modes: `STANDALONE` vs `LINKED` (`catalog-source.ts`, `link.service.ts`)
1. **`STANDALONE` Mode:**
   - POS uses its own `PosCategory`, `PosItem` (single `barcode`, `price`, `costPrice`, `trackStock` toggle, `lowStockAt`, `openPrice`, `isFavorite`), and per-outlet `PosStockCounter`.
   - On checkout, `takeOwnStock` decrements `PosStockCounter` inside the sale transaction (`POSTED` or `EXCEPTION` if counter goes below zero).
2. **`LINKED` Mode (Active on `gokutraders`):**
   - Activated via **POS → Link to Inventory** wizard (`link.service.ts`): matches existing POS items to Inventory by **barcode first, then SKU** (`InventoryPublicService.matchItems`), migrates unlinked POS items into Inventory, and optionally initializes opening balances at each outlet's mapped Inventory location.
   - **Strict Isolation (`InventoryPublicService`):** POS never queries `inv_*` tables directly. Catalog search, barcode/SKU lookup, category filter, and live `available` quantity at `outlet.inventoryLocationId` (or default location) come from `InventoryPublicService.catalogSnapshot` (`deletedAt: null`, `isSellable: true`).
   - Product prices, VAT categories, and stock levels are read-only in POS while linked; `openPrice` and `isFavorite` default to `false` for Inventory-sourced items (`fromInventory` in `catalog-source.ts:37-56`).

#### 3.2 Outlets, Registers, Shifts & Staff Security
- **Outlets & Registers (`outlets.service.ts`, `device-setup.tsx`):** Multi-outlet support, each with an optional mapped `inventoryLocationId`, custom receipt header, and POS registers (`code` embeds into invoice numbering). Registers can be **device-locked** using a one-time manager activation code stored in browser `localStorage` (`use-register-device.ts`).
- **Shift & Cash Drawer Control (`shifts.service.ts`):** When `requireShift` is enabled, cashiers open a shift with `openingFloat`, record mid-shift cash movements (`CASH_IN`, `CASH_OUT`, `SAFE_DROP`, `PETTY_CASH`), and perform a **blind close** (cashier enters denomination breakdown & counted cash without seeing `expectedCash` unless they hold `pos.shift.view_all`), logging `variance`.
- **Manager PIN Approvals (`approvals.service.ts`):** High-risk actions (`DISCOUNT` above `cashierDiscountLimit` default 5%, `PRICE_OVERRIDE`, `VOID`, `RETURN_WINDOW` beyond `returnWindowDays` default 30, high `REFUND` above `refundApprovalAbove`) prompt for a manager's 4-6 digit PIN (`PosStaffPin`, scrypt hashed, 5 failures → 15-min lockout), returning an HMAC-signed 10-minute approval token.

#### 3.3 Checkout, Pricing, Promotions, Tenders & Fault-Tolerant Sync
- **Server-Side Pricing Authority (`totals.ts`, `promotions.ts`):** The till cart (`cart.ts`) is a thin reducer; live preview (`POST /checkout/preview`) and final sale (`POST /sales`) execute identical deterministic backend math:
  1. `gross = roundMoney(qty × unitPrice)`
  2. Automatic promotions (`PERCENT` or `FIXED`, `ITEM`/`CATEGORY`/`BILL` scopes, date ranges, `minSpend`, `usageLimit`, `memberOnly`, `couponCode`, `priority`): single best line promo + single best bill promo.
  3. Cashier line discount → proportional cashier bill discount (cent rounding drift placed on last non-zero weight line).
  4. Nepal VAT (`vatRegistered`, `vatRate` default 13%, `priceIncludesVat` inclusive vs exclusive extraction, `TAXABLE` vs `EXEMPT`/`ZERO_RATED`) + configurable `roundingStep` (`0`, `1`, `5`).
  5. Invoice classification (`TAX` Tax Invoice vs `ABBREVIATED` Abbreviated Tax Invoice based on `abbreviatedLimit` / customer PAN).
- **Split Payments & Customer Ledgers (`payment-dialog.tsx`, `customers.service.ts`):**
  - Supports combining multiple tenders in one bill (`cash` with quick notes `100/500/1000/2000` + change calculation, card, `eSewa`, `Khalti`, `FonePay`, bank, `gift_card`, `store_credit`, `loyalty` points).
  - Selecting a customer allows remaining unpaid balance (`due`) to post as **Credit sale** (within `creditLimit - creditBalance`, when `allowCreditSales = true`) and earns/redeems `LOYALTY` points (`loyaltyEarnPer`, `loyaltyPointValue`).
  - Supported operations: **Hold/Resume bills** (`pos_held_bills`), **Void** (same-shift untouched sale with Manager PIN), **Returns** (`returns.service.ts`: line-by-line, `RESELLABLE` vs `DAMAGED`, refunds to cash/card/wallet/`store_credit`, blocks refunding to `gift_card`/`loyalty`).
- **Crash-Safe Checkout & Sync (`post-sale.ts`, `stock-sync.ts`):**
  - Client generates a stable UUID `saleId` (`crypto.randomUUID()`) when the payment dialog opens so retries/batch syncs (`POST /sales/sync`) are idempotent.
  - In `LINKED` mode, **the POS sale commits first**, then `postSaleToInventory` runs afterward with `allowNegative: true` and writes FIFO/weighted `unitCost` back onto `PosSaleLine`. A stock shortage (`EXCEPTION`) or transient inventory error (`FAILED`) never blocks a customer checkout at the counter and can be retried from Sale Detail.
- **Receipts & 16 POS Reports:** Browser `window.print()` via `Receipt` component formatted for **80mm thermal** or **A4 Tax Invoice**, displaying Nepali BS + AD dates, seller/buyer PAN/VAT, `printCount` tracking with `copyLabel` ("COPY") on reprints. Reports (`reports/index.ts`) cover 16 sales, hourly, item, category, cashier, payment, customer, outlet, VAT, discount, return, shift, margin, promo, credit-outstanding, and End-of-Day Z-reports.

---

### 4. Real-World Comparison: How We Compare vs Production Systems

Compared against real-world retail/wholesale POS + Inventory suites (**Odoo Inventory/POS, Square for Retail, Shopify POS, Vyapar, and Nepali IRD-certified ERPs**):

| Dimension | Current `workspace-by-crown` State | Real-World Benchmark | Gap / Assessment |
| :--- | :--- | :--- | :--- |
| **1. Ledger Integrity & Concurrency** | Append-only DB ledger + `FOR UPDATE` locks + `decimal.js` + idempotency keys; sale-first POS sync | Eventual consistency or weak row locks in many SMB apps | **Strength:** Financial/qty integrity on the backend is already enterprise-grade. |
| **2. Accounting / GL Integration** | **0% integrated.** `acc_*` and `inv_*`/`pos_*` are separate silos (`acc_items` & `acc_stock_movements` are independent). | GRN credits AP Clearing/Vendor, Sales/COGS/VAT/Cash/Wallets post balanced journals automatically | **Critical Gap:** Users purchasing both Accounting + Inventory/POS expect Inventory valuation, COGS, Purchase Bills, and POS Z-Reports to post into General Ledger automatically. |
| **3. Product Modeling (Variants & Kits)** | Flat 1-SKU-per-row model (`InvItem`); no variants or bundles | Size/Color/Storage attribute matrix, composite bundles/kits/BOMs | **Major Gap:** Fashion, footwear, electronics (storage/color), and hamper/combo retail require parent-variant matrices and virtual bundles. |
| **4. Item Creation & Opening Stock UX** | 20+ fields in one flat modal; `openingQty` vanishes silently on `BATCH`/`SERIAL`; no inline batch/serial opening capture | Progressive Quick Create (Name, Unit, Price, Tax) + expandable tabs; inline opening stock batch/serial/cost modal | **High-Friction UX:** Directly causes confusion ("too many fields", unexpected "Out of stock" after creating serial/batch items). |
| **5. Serial / Batch Selection at POS** | POS `stock-sync.ts` sends only `{ itemId, qty }`; engine auto-pops oldest `IN_STOCK` serial (`id ASC`) or FEFO batch | Till prompts cashier to scan/pick the exact IMEI/Serial or Batch sold and prints IMEI on the customer's warranty invoice | **Major Gap (Electronics/Pharmacy):** Selling phones (`Iphone 18 Pro Max`) at POS without capturing which exact IMEI left makes warranty tracking inaccurate. |
| **6. Offline Mode & Till Hardware** | Backend idempotent `/sync` endpoint exists; Frontend has **no IndexedDB/Dexie offline queue or Service Worker**; Printing uses browser `window.print()` CSS | Offline-first IndexedDB catalog + local bill queue, direct ESC/POS USB/Network thermal print + auto cash-drawer kick + ZPL/thermal barcode labels | **Major Retail Gap:** Internet drop at a counter stops billing today; browser print dialog slows down high-volume counters and cannot kick cash drawers or print shelf barcode stickers. |
| **7. Nepal IRD / CBMS Compliance** | Has PAN/VAT, `TAX` vs `ABBREVIATED` invoice, BS+AD dates, reprint `COPY` counter, append-only audit log | IRD CBMS API real-time invoice sync, Annex/Materialized View export, forced customer PAN/Tax Invoice prompt above Rs. 10,000 threshold, fiscal-year auto reset | **Partial:** Invoice formatting & audit foundations exist, but CBMS API submission, IRD report exports, and enforced PAN threshold UX in the till need wiring. |
| **8. Purchasing → Supplier Bills (3-Way Match)** | PO → GRN (with landed costs) → Vendor Return; explicitly excludes supplier bills ("Not built" in `docs/inventory/PLAN.md`) | PO ↔ GRN ↔ Supplier Bill 3-way match, AP aging, landed cost vendor bills | **Gap:** Cannot verify vendor invoices against partial GRNs or track vendor payables inside Inventory/Accounting. |
| **9. Stock Counts for Tracked Items** | `stock-counts.service.ts` filters `trackingType: "NONE"` — excludes all `BATCH` & `SERIAL` stock from count sheets | Count batches by lot/expiry and verify serials by barcode scan checklist | **Gap:** Warehouses with electronics or medicines cannot run formal physical stocktakes on tracked SKUs. |
| **10. Multi-UoM Selling & Price Tiers at POS** | Inventory has `InvUomConversion` (e.g., Carton = 12 Pcs) & `InvPriceList`, but `catalogSnapshot` only exposes `baseUom` & single `sellingPrice` | Scan case barcode → adds 1 case (deducts 12 base units) at wholesale/tier price | **Gap:** Wholesale/grocery counters cannot switch selling units (piece vs dozen/box) or apply customer price tiers at the till. |
| **11. Stock Adjustment Valuation UX** | `AdjustmentForm` UI does not ask for `unitCost` on `ADJUSTMENT_PLUS`; relies on fallback item `purchasePrice` | Prompt for unit cost when adding "Found" or "Opening" stock so inventory book value & FIFO layers stay accurate | **UX/Costing Gap:** Positive adjustments can enter FIFO layers at stale/zero cost if `purchasePrice` was `0`. |
| **12. Linked Metadata & Negative Stock Guardrails** | Linked POS forces `isFavorite: false`, `openPrice: false`, `lowStockAt: 0`; POS always passes `allowNegative: true` | Keep POS quick-tile favorites/open-price even when linked; allow configuring "Warn / Manager PIN / Block" on zero stock at till | **Medium Gap:** Cashiers lose favorite grid organization in `LINKED` mode and can accidentally oversell negative stock without confirmation. |
| **13. Promotions & Live Digital Payments** | Single best `ITEM`/`CATEGORY`/`BILL` promo (`PERCENT`/`FIXED`), coupons, gift cards, loyalty, split manual reference Entry | BOGO / Mix-and-Match / Tiered qty promos; dynamic QR API & live payment confirmation for FonePay / eSewa / Khalti | **Medium Gap:** Modern Nepali counters prefer dynamic scan-and-verify QR instead of manually typing transaction codes. |
| **14. Vertical Depth (F&B / Cafe)** | Pure retail register (held carts, barcodes) | Table management, KOT/kitchen display, item modifiers | Deliberately excluded per `docs/pos/PLAN.md` (acceptable if targeting Retail/Wholesale first). |

---

### 5. Recommended Changes Roadmap (Prioritized)

#### P0 — High-Impact UX & Correctness Fixes (Quick Wins)
1. **Refactor Inventory `ItemFormContent` (`item-form.tsx`) with Progressive Disclosure:**
   - Default view: **Essentials only** (`Name`, `Base Unit`, `Selling Price`, `Purchase Price`, `VAT`, `SKU` optional/auto, `Track Stock`, `Opening Stock` when `NONE`).
   - Collapse **Catalog & Barcodes**, **Pricing & Price Lists**, **Replenishment (Reorder/Min/Max/Lead Time)**, **Unit Conversions**, and **Flags (`Can be bought` / `Can be sold` / `Batches expire`)** into tabs or an "Additional details" accordion.
2. **Fix Opening Stock Onboarding for `SERIAL` & `BATCH` Items:**
   - Instead of silently hiding opening stock when switching to `SERIAL`/`BATCH`, reveal an inline **Initial Batch / Serial Numbers** input section (or show a post-save action banner *"Item created with 0 stock — Receive goods / Add initial serials now"* linking directly to `/inventory/receipts/new` or `/inventory/adjustments/new`).
   - Add an optional **Unit cost** field on `AdjustmentForm` for `+ Add` lines, and warn clearly if `isPurchasable` (**"Can be bought"**) is unchecked (explaining why the item won't appear in Purchase Orders or Goods Receipts).
3. **Serial/Batch Picker at POS Checkout (`LINKED` mode):**
   - Expose `trackingType` and available batches/serials from `InventoryPublicService`, prompt the cashier to scan/select the exact IMEI/Serial (or batch) during till checkout, pass `serials`/`batchNo` inside `stock-sync.ts`, and print the sold serial number on the receipt/tax invoice.
4. **Preserve POS Quick-Sale Ergonomics in `LINKED` Mode:**
   - Allow POS-level metadata (`isFavorite`, `openPrice`, quick-grid order, out-of-stock confirmation / manager override rule) on top of linked Inventory items.

#### P1 — Core Platform Integration & Nepali Market Readiness
5. **Accounting ↔ Inventory/POS Auto-Posting Bridge:**
   - Publish balanced journal entries inside `acc_journal_entries` on key events: Goods Receipt (Inventory DR / GRN-AP Clearing CR), Sales & POS Shift Settlement (Cash/Bank/Wallet/AR DR, Sales Revenue & VAT Payable CR, COGS DR / Inventory CR), Stock Adjustments/Shrinkage, and Returns.
   - Reconcile/unify `pos_customers` credit balances with `acc_parties` AR and add **Supplier Bills + 3-Way Match (PO ↔ GRN ↔ Bill)**.
6. **Complete Nepal IRD / CBMS Workflow in POS:**
   - Add CBMS invoice sync queue (`PosSale` sync status + retry), IRD Materialized View & Sales/Return Register export, and enforce customer Name/PAN prompt at checkout whenever a bill crosses `abbreviatedLimit`.

#### P2 — True Retail Counter & Warehouse Production Features
7. **Offline-First POS PWA Shell:**
   - Implement browser **IndexedDB (Dexie)** mirror for active catalog + offline draft/completed bill queue + Service Worker app shell, submitting queued bills automatically via the existing idempotent `POST /sales/sync` POS API on reconnect.
8. **Direct Thermal Printing, Cash Drawer & Barcode Labels:**
   - Add ESC/POS bridge (QZ Tray / WebUSB / WebSerial) for instant silent 80mm receipt printing & drawer kick, plus Inventory **Barcode / Price Sticker Label Printer** (PDF + thermal tag templates).
9. **Support `SERIAL` & `BATCH` Items in Stock Counts + Multi-UoM POS Selling:**
   - Extend `stock-counts.service.ts` to count batches by lot and serials by checklist/scan; expose UoM conversions & customer price lists via `InventoryPublicService` so POS supports pack/box barcodes and wholesale prices.

#### P3 — Scale & Advanced Retail Capabilities
10. **Product Variants (Size/Color/Storage Matrix)** & **Composite Kits/Bundles**.
11. **Advanced Promotions (BOGO, Buy-X-Get-Y, Qty Tiers)** & **Live FonePay / eSewa / Khalti Dynamic QR Verification**.
12. **Automated Frontend E2E Suite** (Playwright) covering PO → GRN → Linked POS Checkout → Return → Accounting reconciliation.

