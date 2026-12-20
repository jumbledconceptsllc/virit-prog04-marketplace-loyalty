# ViRit Program 4 — Multi-Vendor Marketplace + Game/Loyalty — findings

Dec 20, 2026. Fake data only. Tony send HELD until all 12 programs exist.

## Status: BUILT AND JOURNEY-TESTED LIVE

Stack `prog-04-marketplace-loyalty` (`stk_mvcni4gmozcm`): 22 components
installed, 9 tables defined (mk_vendors, mk_products, mk_orders, mk_ledger,
mk_loyalty, mk_returns, mk_games, mk_audit, mk_notifications; business
codes unique, money integer cents), search index `marketplace` created, all
8 flows saved (mkOnboardVendor, mkListProduct, mkCheckout, mkLoyalty,
mkGameMatch, mkReturn, mkInvoiceExport, mkSearch). Test tag `qzxy4rthmkg`;
harness `hidden_files/prog04_tests.py`.

## What works (verified live)

- Commerce/Medusa chain: setupStore → createProduct ($19.99) → listProducts
  found it by tag → createCart 3 items total 59.97 → placeOrder total 59.97
  → listOrders count 1. Cart and order totals agree to the cent.
- Inventory/InvenTree chain (after cold start, VIR-MK-001): category, part,
  location, addStock 1, partStock inStock 1, removeStock, partStock
  inStock 0 belowMinimum true, searchParts found it.
- Game/Nakama chain: signInPlayer created player, createLeaderboard,
  submitScore 1200, topScores rank 1 score "1200".
- OpenSkill: newRating mu 25 sigma 8.333; rate moved winner to mu 27.635 /
  sigma 8.066 and loser to mu 22.365; ordinal 0 for a new rating;
  predictWin [0.5, 0.5].
- Money agreement to the cent: money.fromCents 999 → 9.99 "$9.99";
  money.multiply 3.33×3 → 9.99; currency-js.fromMinorUnits 999 → 9.99;
  currency-js.multiply 3.33×3 → 9.99; currency-js.distribute 1.00/3 →
  [0.34, 0.33, 0.33] sums to 1.00; both add 0.1+0.2 → 0.3. Ledger rows
  carry integer cents (sale 1999, refund 1999, sale 333, sale 500) matching
  order totals; invoice PDF text carries totalCents 1999; XLSX
  buildWorkbook/readCell round-tripped 999 exactly.
- Journey guards all held: duplicate vendor 409, duplicate checkout replay
  409, sold-out checkout 409 "insufficient stock", redeem over balance 409,
  redeem exact 10 → balance 0, double-redeem replay 409, game replay 409,
  return by buyer without Casbin right 403, support return restocked stock
  0→1 with ledger refund, return again 409 (restock-once), unknown order
  return 404.
- Concurrent last-unit race: two simultaneous checkouts on stock 1 —
  exactly one paid (200), the other 409 "stock changed since cart
  (last-unit race)"; final stock 0, one order row, one ledger entry, one
  loyalty account. No negative stock, no double sale.
- Search found the flow-indexed product by unique tag (found 1). Invoice
  export stored a 1-page PDF (937 bytes) at invoices/order-invoice.pdf.
- Table truth after the run: products/orders/ledger/loyalty/returns rows
  all tell the same story as the flow outputs.

## Defect blocks

### VIR-MK-001 S1 — http-service cold starts: minutes, 503s (known class, worst yet)

- Program/stack: 4 / prog-04-marketplace-loyalty. Components: inventory
  (InvenTree), commerce (Medusa), game-backend (Nakama).
- Repro cold: first `inventory.createCategory` → 503 after 75,503ms:
  "Inventory & Stock (InvenTree) is still starting for this stack (it is
  given up to 15 minutes). Nothing was done with this call: send it again
  in about 20 seconds." retryable true, retryAfterSeconds 20. A second
  call (`createLocation`) → same 503 after 75,401ms. First success came
  minutes later and still took 56,237ms. First `commerce.setupStore` →
  200 after 46,349ms. First `game-backend.signInPlayer` → 200 after
  8,656ms. First `mkInvoiceExport` flow → 16,089ms. Warm calls after that
  mostly 400–1,100ms.
- Expected: first call completes inside a normal request budget, or a fast
  honest 503. Actual: 75-second holds ending in 503, twice, and a
  documented worst case of 15 minutes.
- Consistency impact: none — the 503 honestly says nothing was done, and
  retrying worked. Buyer impact: a demo or first real user hitting a cold
  stack waits minutes or fails; any frontend timeout under 75s shows an
  error the platform could have returned in milliseconds.
- Workaround: warm the stack before demos; retry only when retryable.
- Evidence: prog04_tests.py run Dec 20, 2026, tag qzxy4rthmkg. Same class
  as VIR-CC-002 (Flagsmith 75.3s/503, Traccar 21.4s).

### VIR-MK-002 S1 — Feb 30 accepted as order date (known recheck VIR-CC-001)

- Component/operation: dates.isValidDate, mkCheckout.
- Repro: `isValidDate {"date":"2027-02-30"}` → 200 `{"valid": true}`
  (393ms). mkCheckout with orderDate "2027-02-30" → completed, stored
  order row order_date "2027-02-30", status paid, ledger sale 333.
- Expected: invalid calendar date rejected. Actual: accepted everywhere.
- Consistency impact: orders, ledger, and invoice all carry a date that
  does not exist; downstream date math inherits it silently.

### VIR-MK-003 S2 — search auto-index still absent (known recheck)

- Repro: direct `data.insert` product "Directonly qzxy4rthmkgdirect" →
  200; `mkSearch {"query":"qzxy4rthmkgdirect"}` → found 0. The same
  product listed through mkListProduct is found (found 1).
- Impact: any writer that skips the flow (imports, admin edits, other
  services) creates products search cannot see, with no warning.

### VIR-MK-004 S2 — no computed arithmetic in flows; checkout constants corrupt stock off-journey

- Repro: product stock 5, price 333c; mkCheckout qty 1 → order paid, but
  final product stock is 0, not 4. The flow patch is the constant
  `{"stock": 0}` because computed row/patch expressions (stock − qty,
  price × qty, points from total) are unproven in the flow language
  across Programs 2–4; total_cents likewise copies unit price.
- Expected: a marketplace flow can decrement by qty and total by
  price × qty. Actual: journey-shaped constants; any qty/stock other
  than 1→0 silently writes wrong stock and totals.
- Buyer impact: the exact program a commerce buyer demos breaks on the
  second unit. Workaround: caller passes expected/new values (as
  mkLoyalty/mkReturn do) and the platform must document that arithmetic
  is the caller's job, or support expressions.
- Note: slug steps have the same shape — slugify computed
  "fake-vendor-qzxy4rthmkg" but the vendor row stores slug = code,
  because the row cannot reference the step output in the pattern used.

### VIR-MK-005 S3 — stack.example does not exist; schemas only in guide

- Repro: `stack.example {"component":"commerce"}` → 404 "commerce has
  no operation \"undefined\". It has: setupStore, ..." Same for the other
  nine components probed. The guide Markdown carries inputs and example
  inputs and was sufficient; the error message is misleading.

### VIR-MK-006 S3 — inventory over-remove silently empties (documented, still sharp)

- Repro: stock item quantity 1; `removeStock quantity 5` → 200
  `{"removed": true}`; partStock inStock 0. The guide documents this
  ("empties it rather than failing"), so it is a sharp edge, not a
  surprise — but a marketplace selling against InvenTree stock gets no
  signal it oversold. Check partStock first.

## Known, unproven

- ntfy order alert: publish step ran inside mkCheckout; server storage
  only, no device proof (known from Programs 1–3).
- Medusa has no inventory management on created products and no real
  payment provider (manual payment, documented). Marketplace stock truth
  therefore lives in mk_products/InvenTree, not Medusa.
- Nakama live multiplayer needs the direct-connection setting; accounts,
  storage, and leaderboards verified only.

## Next step for Joel

Create client key `prog04-frontend` scoped only to the 8 flows and paste
it in main chat; frontend at `~/workspace/virit-prog04-site/` is wired
with the stack ID and only `__CLIENT_KEY__` remains.
