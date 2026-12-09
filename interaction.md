# Interconnection: Accounting ↔ Inventory ↔ POS

Status: **proposal for the owner to verify** (written 2026-12-09).
Step 0, the Inventory + POS bundle, is already built and tested (see §2).
Nothing else in this document has been built yet. The work follows this plan
once the owner approves it or marks changes.

This file sits alongside `sync.md`. `sync.md` holds the detailed journal
designs (shift Z-report, GRN clearing, tender clearing), and this file reuses
them. Where the two disagree, this file wins; the differences are listed in
§12.

---

## 1. The short answer

| Question | Answer |
| :--- | :--- |
| If a tenant buys Inventory or POS, do they get the other one? | **Yes, built now.** One paid subscription grants both, for the same term. |
| Is Accounting bought separately? | Yes. Accounting is always its own purchase. |
| Without Accounting, do Inventory + POS keep their own items and invoices? | Yes. They work fully on their own; nothing goes to Accounting. |
| With Accounting only, is everything separate? | Yes. Accounting keeps its own items, stock and parties, exactly as today. |
| When all three are subscribed, is there one item list? | **One master list per kind of item.** Physical goods live in Inventory (`InvItem`), and Accounting keeps a *linked mirror* row (`AccItem.inventoryItemId`). Services live only in Accounting. |
| Do we build one shared `Item` model for all products? | **No.** Each product keeps its own table. We *link* them: one side owns the data and the other side mirrors it. §5 explains why. |
| Inventory/POS used for a month, then Accounting bought? | Accounting starts on a **go-live date** with **opening balances** taken from Inventory/POS. Optionally, history can be **back-posted** from the start of the current fiscal year. See §7. |
| Accounting used for a month, then Inventory/POS bought? | Accounting's goods are **moved into Inventory** with their current stock as opening stock. Past invoices stay in Accounting untouched. Stock is counted in Inventory from the go-live date onward. See §8. |

---

## 2. Step 0: Inventory + POS bundle (done)

**Rule:** Inventory and POS are sold as a pair. A subscription to either one
grants both.

**How it works.** The companion product gets **no subscription row of its
own**. Its access is *derived* from the paid subscription, so it starts,
renews, expires and is cancelled together with it. The worker, the console and
the payments flow need no special cases.

| Where | Change |
| :--- | :--- |
| `backend/src/modules/entitlements/entitlements.service.ts` | `BUNDLED_PRODUCTS = { INVENTORY: [POS], POS: [INVENTORY] }`. `hasEntitlement(POS)` is true when POS **or** Inventory is active. `getEntitlements()` adds the companion with `includedWith: "INVENTORY"` (or `"POS"`). When both were bought, the longer-lived grant wins. |
| `backend/src/modules/billing/billing.service.ts` | Checkout refuses to sell a product that is currently *included* (409 `INCLUDED_IN_BUNDLE`, "renew Inventory Management to keep both"). It also refuses while the partner product has a payment pending (409 `CHECKOUT_PENDING`). `GET /tenant/billing` now also returns `entitlements`. |
| `frontend/packages/types/src/tenant.ts` | `Entitlement.includedWith`, `BillingOverview.entitlements`. |
| `frontend/apps/tenant/src/features/billing/billing-view.tsx` | The companion card shows **"Included · Included with your Inventory Management subscription · Until …"** in place of a Subscribe button. |
| `backend/tests/integration/billing/bundle.test.ts` | 6 tests: either product grants the other, the API opens for it, the companion cannot be bought, pending is blocked, access ends together, and the longer grant wins. |

Sidebar, route guards (`requireEntitlement`), the dashboard tabs and the POS
link wizard all read entitlements, so they pick up the bundle with no change.

**Still for the owner to decide (business, not code):**
- **Pricing.** Today Inventory and POS have separate plans and prices. With the
  bundle, a tenant can buy the *cheaper* of the two and get both. Choose one:
  (a) give both products the same plans and prices, or (b) hide one product's
  plans on the pricing page and sell it as "Inventory + POS". **Recommendation:
  (b).** Sell it under Inventory Management, with the tagline "includes POS".
- **Marketing copy.** The pricing page and product taglines should say that
  the two come together.
- Existing tenants who already pay for **both**: nothing breaks, because the
  longer grant wins. At renewal they should renew only one of them.

---

## 3. The combinations that can exist

Because of the bundle, only **three** product combinations are possible.
Lead Management is independent of all of them (see §11).

| # | Subscribed | Item master | Stock engine | Parties | Ledger (GL) | Sync |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | **Accounting only** | `AccItem` (goods + services) | `AccStockMovement` (weighted average) | `AccParty` | Accounting | none: works as today |
| B | **Inventory + POS** | `InvItem` (POS sells from it, LINKED) | `InvStockLedger` (FIFO/avg, batch/serial) | `InvSupplier`, `PosCustomer` | none | POS ↔ Inventory (already built) |
| C | **Accounting + Inventory + POS** | Goods: `InvItem` → mirrored to `AccItem`. Services: `AccItem` only. | `InvStockLedger` only (Accounting's stock is frozen) | `AccParty` is the financial master. `InvSupplier`/`PosCustomer` link to it. | Accounting | Inventory/POS → Accounting (this plan) |

"Accounting + Inventory without POS" and "Accounting + POS without Inventory"
**can no longer happen**. That removes half of the cases in `sync.md`.

**POS inside the bundle.** POS can still run STANDALONE (its own `PosItem`
catalog), but in a bundle that only wastes the Inventory half.
**Recommendation:** new POS setups start **LINKED** automatically, with the
default outlet mapped to the default Inventory location. Workspaces that
already have STANDALONE POS data see a banner: "Connect POS to Inventory",
which opens the existing link wizard. The STANDALONE code stays for now; we
do not delete it.

---

## 4. Linking switch and go-live date

Sync is never implied by the subscription alone. It is an explicit **link**
with a date:

```
acc_settings.inventoryLinked   Boolean   @default(false)
acc_settings.linkedAt          DateTime? // go-live date: the cutover
acc_settings.linkStatus        NONE | SETTING_UP | LINKED | PAUSED
```

- **Link on** happens when both sides are entitled **and** the owner finishes
  the Link Wizard (§9). For a brand-new tenant who buys everything on day 1,
  the wizard has nothing to match, so it links in one click (or
  automatically).
- **go-live date (`linkedAt`)** is the line between *before* (brought in as
  opening balances) and *after* (synced event by event). The default is today.
  The owner may pick an earlier date inside the current fiscal year; see
  back-posting in §7.3.
- **PAUSED** means the link was made, but one side's subscription is no longer
  active (§10). Data is kept and syncing resumes after renewal.

Every sync call checks, at the moment of the event:
`linkStatus === LINKED && hasEntitlement(ACCOUNTING) && event date >= linkedAt`.

---

## 5. Items: one model or linked models?

### Decision: separate tables, one owner, linked mirror

We do **not** build a single shared `Item` table, for three reasons:
1. Each product must keep working alone (combinations A and B). A shared
   table would force every product to carry everyone else's fields and rules.
2. When a subscription ends, its data must stay readable and the other
   product must keep working. With separate tables, unlinking is a flag flip.
   With a shared table, it becomes a migration.
3. Accounting has posted, immutable invoices that point to `AccItem.id`.
   Those ids must never change.

### How the mirror works (combination C)

```
InvItem  (owner of: name, sku, barcodes, unit, prices, VAT category, tracking, stock)
   │ 1 : 1   one-way sync, Inventory → Accounting
   ▼
AccItem  (mirror) + inventoryItemId @unique   + source = INVENTORY
         (owner of: incomeAccountId, expenseAccountId, taxRateId: Accounting-only fields)
```

- **New fields on `AccItem`:** `inventoryItemId String? @unique` and
  `source ACCOUNTING | INVENTORY @default(ACCOUNTING)`.
- When an item is **created or edited in Inventory**, an
  `AccountingPublicService.upsertItemMirror()` call, in the same transaction,
  creates or updates the `AccItem` (name, code = sku, barcode, unit, sale and
  purchase price, VAT category, `type = GOODS`, `trackStock = true`).
- In **Accounting**, a mirrored item is **read-only** except its GL accounts.
  The form shows "Managed in Inventory · Open in Inventory ↗".
- When **"Add item"** is used in Accounting while linked:
  - **Goods** are created in Inventory through
    `InventoryPublicService.createQuickItem()`, and the mirror follows.
  - **Services** (delivery charge, repair, consulting) are created as plain
    `AccItem(type = SERVICE)`. Inventory never sees them.
- Accounting invoice and bill screens keep using `AccItem` ids, so invoices,
  item-wise reports and the item picker do not change.
- **Why a mirror rather than a second foreign key on the invoice line**
  (`sync.md`'s option): every accounting query, report and the invoice UI
  already work with `AccItem`. A second FK would mean "two catalogs" in every
  query. The mirror costs one duplicated name and price row, but only one side
  ever edits it, so it never conflicts.

### Field ownership in combination C

| Field | Owner | Others |
| :--- | :--- | :--- |
| Name, SKU/code, barcodes, unit, category | Inventory | Accounting and POS read |
| Selling / purchase price | Inventory | Accounting invoice uses it as the default rate (editable per line) |
| VAT category | Inventory | Accounting uses it on lines |
| Stock qty, cost, batches, serials | Inventory | Accounting reads through `InventoryPublicService` |
| Income / expense GL account, tax rate | Accounting | — |
| POS favourite, open price, chip colour | POS (`PosLinkedItemPref`, from `sync.md`) | — |
| Services | Accounting | — |

### Parties (customers / suppliers)

The same pattern applies. **`AccParty` is the financial master** (balance,
ageing, statements):
- `InvSupplier.accPartyId` (nullable, unique). Creating a supplier in
  Inventory while linked creates or links an `AccParty(SUPPLIER)`.
- `PosCustomer.accPartyId` (nullable, unique). This is linked **only when
  needed**: the customer takes **credit** or gives a **PAN** for a tax
  invoice. Walk-in and loyalty-only customers stay POS-only.
- Matching during the wizard uses PAN, then phone, then name (dry-run first).

---

## 6. What syncs and when (combination C, after go-live)

All entries go through the existing Accounting `PostingService`. That keeps
balanced entries, immutable lines and period locks. Every entry carries
`sourceType` + `sourceId`, so a retry can never post twice. The account codes
are the seeded chart's (`1200 Inventory`, `5200 COGS`, `5300 Stock adjustment`,
`2100 AP`, `1100 AR`, `1300 Input VAT`, `2200 Output VAT`, `3900 Retained
earnings`), plus new `2150 Goods received not billed` and POS tender clearing
accounts.

| Event (where it happens) | Stock effect | Accounting entry |
| :--- | :--- | :--- |
| Goods receipt / GRN (Inventory) | +qty at landed cost | Dr 1200 Inventory / Cr 2150 GRN clearing |
| Purchase bill from a GRN (Accounting) | none (already received) | Dr 2150 + Dr 1300 Input VAT / Cr 2100 AP (price difference → variance) |
| Purchase bill directly in Accounting (no GRN) | Accounting asks Inventory to receive (default location) | Dr 1200 + Dr 1300 / Cr 2100 AP |
| Vendor return (Inventory) + debit note (Accounting) | −qty | Dr 2100 AP / Cr 1200 + Cr 1300 |
| Stock adjustment − / + (Inventory, when POSTED) | ∓qty at FIFO/avg | Dr/Cr 5300 Stock adjustment ↔ 1200 |
| Transfer between warehouses | moves | none (lost in transit → 5300) |
| Sales invoice with goods (Accounting, B2B) | Inventory issues stock (FIFO/FEFO) and returns the cost | Dr 1100 AR / Cr 4100 Sales + 2200 VAT; Dr 5200 COGS / Cr 1200 |
| Credit note (Accounting) | Inventory takes the goods back at the original cost | reverse of the above |
| POS sale (till) | already deducts stock in real time | **nothing per sale** (see the next row) |
| POS **shift close** | — | **One balanced JV per shift**: Dr cash / card / wallet clearing / AR (credit sales, per party) / Cr 4100 Sales + 2200 VAT; Dr 5200 / Cr 1200 at the sum of the sale-line costs; cash short/over. Details in `sync.md` §5.3. |
| POS credit repayment at the till | — | Receipt: Dr cash / Cr 1100 AR (party) |
| POS tax invoice (PAN customer) | — | Goes into the Accounting VAT sales register / CBMS queue |

**Sync status on every source document** (`InvGoodsReceipt`, `InvAdjustment`,
`InvVendorReturn`, `PosShift`):
`accountingSync: NOT_APPLICABLE | PENDING | POSTED | FAILED`, plus
`accountingEntryId` and `accountingNote`.

**Operations never stop because of Accounting.** If the period is locked or
an account mapping is missing, the stock movement still happens. The document
is marked `FAILED` and appears in **Accounting → Sync queue** with a "Retry"
button.

---

## 7. Condition 1: Inventory + POS used for ≥ 1 month, then Accounting bought

Example: a tenant has run Inventory + POS since Baisakh. On Asar 15 they buy
Accounting.

### 7.1 What exists already
- Items with stock and cost in Inventory (FIFO layers or average).
- Suppliers in Inventory (no money balance; Inventory does not track
  payables).
- POS sales, shifts, customers with credit dues (`PosCustomer.creditBalance`).
- No accounting books at all.

### 7.2 Default: cutover with opening balances (recommended)

The wizard sets **go-live = Asar 15** (today) and brings the *position* at
that date into Accounting as opening balances:

| What | Source | Opening entry in Accounting |
| :--- | :--- | :--- |
| Items | every active `InvItem` | mirrored `AccItem` rows (§5) |
| Stock value | Inventory valuation at the go-live date (all warehouses + in transit) | Dr 1200 Inventory / Cr 3900 Opening balance equity |
| Customer credit dues | `PosCustomer.creditBalance > 0` | an `AccParty` per customer + opening receivable (Dr 1100 / Cr 3900) |
| Suppliers | `InvSupplier` | an `AccParty(SUPPLIER)` each. **The amount owed is typed in by the user** (Inventory never knew it). |
| Cash, bank, capital, loans, fixed assets | not in Inventory/POS | the user enters them in Accounting's opening balance screen (existing feature) |
| Gift card / store credit outstanding | POS | Cr 2410 Gift card liability / Dr 3900 |

From the go-live date onward, every event syncs by the table in §6. Before
it, nothing is posted event by event: that history stays visible in
Inventory and POS reports.

**Why this is the default:** it is how every accounting system starts books
mid-year (the "opening balance" method). It is exact, fast and cannot double
count.

### 7.3 Option: back-post history (from the start of the current fiscal year)

Some tenants want a full-year Profit & Loss and VAT register (for example,
the year started Shrawan 1 and Accounting was bought in Poush). For them the
wizard offers:

> "Post my past stock and POS activity from **[date]**" (earliest = first day of the current fiscal year)

- The **go-live date** moves back to that date. The opening stock value is
  taken *as of that date* (the stock ledger can value any past date).
- A background job **replays** every GRN, adjustment, vendor return and
  closed POS shift between that date and today, in date order, as journal
  entries **dated on their original dates**.
- A **dry run first** shows the count of entries, totals by account and any
  problems (missing account mappings, missing costs). Nothing is posted until
  the owner confirms.
- The job is **idempotent** (`sourceType + sourceId`). If it stops halfway,
  it resumes where it left off.
- **What cannot be back-posted:** expenses, salaries, bank charges and
  supplier payments. Inventory and POS never recorded them, so the user must
  enter them (or their totals) by hand. The dry run says this clearly.
- **VAT:** if the tenant already filed VAT returns for those months outside
  the system, the back-posted VAT can differ from what was filed. The dry run
  shows VAT by month so the owner can compare before confirming.
- Never earlier than the current fiscal year, because closed years would need
  year-end re-runs.

---

## 8. Condition 2: Accounting used for ≥ 1 month, then Inventory + POS bought

Example: a tenant has used Accounting since Shrawan, with items, stock
(`trackStock`), invoices and bills. In Mangsir they buy Inventory (POS comes
with it).

### 8.1 What exists already
- `AccItem` rows: goods (some with `trackStock`) and services.
- Stock in `AccStockMovement` (weighted average), already valued in GL 1200
  by Accounting's own postings.
- Parties with balances, and posted invoices and bills that point to these
  `AccItem` ids.

### 8.2 What the wizard does (go-live = today)

1. **Items → Inventory.** Every `AccItem(type = GOODS)` creates an `InvItem`
   (matched first by barcode, then code, then name, if Inventory already has
   some items). The **existing `AccItem` becomes the mirror**: its
   `inventoryItemId` is set and `source = INVENTORY`. Because the `AccItem`
   id stays the same, **every old invoice still points to the right item**
   and item-wise reports run straight across the cutover. Services stay
   Accounting-only.
2. **Stock → Inventory opening stock.** For each `trackStock` goods item:
   on-hand qty and average cost from `AccStockMovement` as at go-live →
   Inventory `OPENING_BALANCE` at the default warehouse.
   **No accounting entry** is made for this, because GL 1200 already holds
   that value. The opening is marked "carried from Accounting" so it is never
   posted twice.
   (Batch/serial items: Accounting has no batch or serial data, so they open
   as plain quantity. The user can split them into batches or serials later
   with an adjustment.)
3. **Freeze Accounting's stock engine.** No new `AccStockMovement` rows are
   written for linked items after go-live. The old rows stay for reports
   before the cutover.
4. **Suppliers.** `AccParty(SUPPLIER/BOTH)` → `InvSupplier` with `accPartyId`
   (so purchase orders can use them). **Customers** become a `PosCustomer`
   only when first used at the till (matched by phone).
5. **Reconciliation check.** Inventory valuation at go-live vs GL 1200
   balance. If they differ (for example, someone posted a manual JV to 1200),
   the wizard shows the variance and offers one adjustment JV.

### 8.3 Past data
- **Past invoices and bills are not replayed into Inventory.** Rebuilding
  FIFO layers from old invoices is unreliable. Inventory's history starts at
  go-live with the opening stock, which is standard practice.
- Accounting's reports before go-live keep using Accounting's own stock
  history. Reports from go-live onward use Inventory.

---

## 9. The Link Wizard (one screen, used for both conditions)

Located at **Accounting → Settings → Connect Inventory & POS**. It appears as
a banner once both sides are entitled.

1. **Preflight:** both subscriptions are active, a fiscal year is open, the
   account map is complete (missing accounts are auto-created: 2150 GRN
   clearing, the gift card liability account, cash short/over, and a tender
   clearing account per POS payment method).
2. **Go-live date:** today (default), or an earlier date in the current
   fiscal year (§7.3).
3. **Items (dry run):** matched, to create in Inventory, to mirror into
   Accounting, and services kept in Accounting. The owner can change a match.
4. **Parties (dry run):** suppliers and credit customers. Match by PAN, then
   phone, then name.
5. **POS payment methods → accounts** (cash → cash in hand, eSewa → eSewa
   wallet account, card → card clearing, credit → AR).
6. **Opening balances / back-posting preview:** totals per account.
7. **Confirm** sets `linkStatus = LINKED`. Large jobs (back-posting) run in
   the worker, with progress.

---

## 10. Other conditions

| Situation | What happens |
| :--- | :--- |
| **Buy all three on the same day** | The wizard has nothing to match: one click (or automatic) links with go-live = today. |
| **Accounting expires while Inventory + POS continue** | `linkStatus = PAUSED`. Inventory and POS keep working. New events are marked `accountingSync = PENDING` (not lost). Accounting data stays in the database, but the product is not accessible (normal entitlement rule). |
| **Accounting renewed after a gap** | The wizard shows "N documents waiting since [date]". Posting them uses the same replay job as §7.3. |
| **Inventory + POS expire while Accounting continues** | Automatic unlink: mirrored `AccItem`s become normal editable items (`source = ACCOUNTING`, `inventoryItemId` kept for re-linking). Accounting's stock engine restarts from Inventory's last on-hand qty and cost (one opening stock movement per item, no GL entry). This is the same idea as the existing POS unlink, which copies the catalog back. |
| **Inventory + POS renewed later** | Re-link through the wizard. `inventoryItemId` is still set, so the items match instantly. |
| **Owner unlinks on purpose** | Same as "Inventory + POS expire". Allowed only by the owner, with a confirmation. |
| **Period locked / mapping missing** | The source document → `FAILED`, and it appears in the sync queue. Operations are not blocked (§6). |
| **POS sale voided or returned after its shift was posted** | Posted as an adjustment in the shift it happens in (a return JV), never by editing the closed shift's entry. |
| **Student (complimentary) and demo workspaces** | Same rules. Entitlements already include complimentary subscriptions. The demo seed should be linked so the demo shows the full flow. |

---

## 11. Lead Management

Lead Management stays independent and is not part of this sync. A possible
later step: when a lead is marked **Won** and Accounting is subscribed, offer
"Create customer in Accounting", which creates an `AccParty` from the lead's
name, phone, PAN and address. This is not in scope now.

---

## 12. Differences from `sync.md`

| Topic | `sync.md` | This plan | Why |
| :--- | :--- | :--- | :--- |
| Combinations | 7 (including Acc+POS and Acc+Inv separately) | 3 (A, B, C) | Inventory + POS are now always together. |
| Goods in Accounting | second FK `inventoryItemId` on `AccDocumentLine` + `AccItemInventoryLink` table | **mirror `AccItem`** with `inventoryItemId @unique` | No change to the invoice and report code; old invoice ids survive a link made after Accounting was in use (condition 2). |
| Timing / cutover | Link wizard only | Explicit **go-live date**, opening balances, optional back-posting, PAUSED/resume | Answers conditions 1 and 2 and the expiry cases. |

Everything else in `sync.md` (GRN clearing, shift Z-report journal, tender
clearing, reconciliation report, account map keys) is adopted as written.

---

## 13. Build order (after the owner approves)

| Phase | Scope | Result |
| :--- | :--- | :--- |
| **0** ✅ | Inventory + POS bundle (entitlements, checkout guard, billing card, tests) | Buying one gives both. |
| **0b** | POS starts LINKED for new setups. "Connect POS to Inventory" banner for existing STANDALONE POS. Pricing and marketing copy. | The bundle behaves as one product. |
| **1** | Schema: `acc_settings.inventoryLinked/linkedAt/linkStatus`; `AccItem.inventoryItemId/source`; `InvSupplier.accPartyId`; `PosCustomer.accPartyId`; `accountingSync` columns; POS method → account map. `AccountingPublicService` (upsertItemMirror, ensureParty, postJournal, reverseBySource). | The foundation. Nothing changes for unlinked tenants. |
| **2** | Item and party mirror (live) + Link Wizard for a **fresh** tenant (all three on day 1). | One catalog across the three products. |
| **3** | Inventory → Accounting postings: GRN, bill from GRN, direct bill, vendor return, adjustments, sales invoice and credit note issuing stock. Sync queue + retry. | Correct 1200 / 5200 / AP. |
| **4** | POS → Accounting: shift-close JV, credit AR per party, repayments, tax invoice register. | Retail sales in the books. |
| **5** | Wizard for **existing** data: condition 1 (opening from Inventory/POS), condition 2 (Accounting goods → Inventory), reconciliation check. | Mid-life tenants can connect. |
| **6** | Back-posting job (§7.3), PAUSED/resume after expiry, unlink. Inventory valuation vs GL 1200 report. | All edge cases covered. |

Each phase ships with integration tests. Tenants that are not linked must see
zero behaviour change, so every existing test must stay green.

---

## 14. Decisions for the owner (please tick or correct)

- [ ] Bundle pricing: (a) same plans on both products, or **(b) sell as
      "Inventory Management (includes POS)"** (recommended).
- [ ] New POS setups start LINKED automatically (recommended: yes).
- [ ] Goods in Accounting use the **mirror `AccItem`** approach (recommended)
      rather than a second FK on invoice lines.
- [ ] Condition 1 default = **cutover with opening balances**. Back-posting is
      optional and allowed only from the start of the current fiscal year.
- [ ] Condition 2 = Accounting goods move into Inventory and old invoices stay
      untouched; **no** replay of old invoices into Inventory stock.
- [ ] POS posts **one JV per closed shift** (not one per sale).
- [ ] When Accounting expires: Inventory and POS events are kept as PENDING
      and can be posted after renewal.





1. Inventory ⇄ POS bundle (fix bhayo)

Ahile tenant le Inventory kine bhane POS pani paauchha, POS kine bhane Inventory pani paauchha. Duitai ko term same hunchha.

- Kasari garyo: companion product ko chhuttai subscription row banaudaina. Access chai paid subscription bata nikalinchha, tesaile start, renew, expire ra cancel sabai sangai hunchha.
  - Main change: backend/src/modules/entitlements/entitlements.service.ts (BUNDLED_PRODUCTS).
- Checkout: included product feri kina khojyo bhane 409 INCLUDED_IN_BUNDLE aauchha. Partner product ko payment pending chha bhane pani kina mildaina.
- Billing page: POS card ma "Included with your Inventory Management subscription · Until …" dekhinchha, Subscribe button aaudaina.
- Tests: naya 6 ota test thape (tests/integration/billing/bundle.test.ts).
  - Backend ko sabai 225 test pass bhayo.
  - Frontend pnpm check (lint + typecheck) pani pass bhayo.
- Browser ma click garera hereko chhaina.

Tapaile decide garnu parne: ahile Inventory ra POS ko plan ra price chhuttai chha. Tyasaile tenant le sasto wala kinera duitai paauna sakchha. Ma "Inventory Management (includes POS)" bhanera eutai product jasto bechna suggest garchhu.

2. Tapaika prashna haru ko chhoto jawaf (detail interconnection.md ma chha)

Separate subscription:
- Accounting matra bhaeko tenant ko sabai kura afnai hunchha: items, stock, parties, invoices. Ahile jastai chalchha.
- Inventory + POS matra bhaeko tenant pani afnai items ra invoices sanga chalchha. Accounting ma kehi jaadaina.
- Bundle le garda aba combination 3 ota matra huna sakchhan: Accounting matra, Inventory + POS, ra tinai ota.

Items ko lagi eutai model banaune ki?
- Eutai shared Item table banaudina. Tara tinai subscribe bhaeko tenant ma item list eutai jasto kaam garchha.
- Goods ko master InvItem hunchha. Accounting ma tyasko read-only copy (mirror) AccItem rahanchha, inventoryItemId le link garera.
- Services chai Accounting ma matra hunchhan.
- Kina yasto:
  - Purana invoice ko item ID badlindaina.
  - Kunai subscription expire bhaye unlink garna sajilo hunchha.
  - Accounting ko report ra invoice ko code change garnu pardaina.

Condition 1: Inventory + POS 1 mahina chalayo, ani Accounting kinyo
- Accounting ko euta go-live date hunchha.
- Tyo din samma ko stock value, POS customer ko credit dues, ra suppliers Accounting ma opening balance bhai aauchhan.
- Go-live pachhi ko har event auto sync hunchha:
  - GRN
  - adjustment
  - vendor return
  - POS shift close (shift pichhe eutai journal entry, sale pichhe hoina)
- Chahiyo bhane current fiscal year ko suru dekhi ko purano activity pani back-post garna milchha. Pahila dry-run preview dekhinchha.
- Tara expenses, salary ra supplier payment Inventory/POS ma kahile record bhaeko thiyena. Tyo chai manually halnu parchha.

Condition 2: Accounting 1 mahina chalayo, ani Inventory + POS kinyo
- Accounting ka goods Inventory ma jaanchhan. Purano AccItem nai mirror banchha, tesaile purana invoice ko link tutdaina.
- Ahile ko stock Inventory ma opening stock bhai aauchha. GL ma feri entry hudaina, kina bhane tyo value pahila nai 1200 Inventory account ma chha.
- Tyo din dekhi Accounting ko afnai stock tracking banda hunchha.
- Purana invoice haru Inventory stock ma replay gardaina.

Aru conditions: document ko §10 ma chhan: Accounting expire hune, Inventory + POS expire hune, renew garda, period lock bhaeko bela, ra duitai sangai kineko bela.

sync.md sanga farak: §12 ma lekheko chha. Mukhya farak duita: combinations 7 bata 3 ma jharyo, ra goods link garna invoice line ma arko FK thapnu ko satta mirror AccItem prayog garchha.

Tapaile verify garnu parne

interconnection.md ko §14 ma decisions ko checklist chha. Tick wa correct garnu hola, ani §13 ko phase order anusar kaam garchhu.

Kehi pani commit garya chhaina. Root ko PLAN.md ra MEMORY.md pani update gareko chhu.




      
