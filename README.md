# ViRit Program 4 — Multi-Vendor Marketplace + Game/Loyalty

Live demo frontend for a ViRit backend stack (`prog-04-marketplace-loyalty`). Fake data only.

A marketplace core composed from the ViRit shelf: vendor onboarding, product listing with barcode and search indexing, checkout with stock guard and optimistic decrement, integer-cents ledger, loyalty points earn/redeem, game result recording, return with restock-once, invoice export rendered to PDF and stored, and search. Medusa (commerce), InvenTree (inventory), Nakama (game-backend), and OpenSkill (skill-ratings) are the unverified-component breakers — probed example-driven at build time, cold-start timing recorded.

## Architecture
- **22 components** — commerce (Medusa), inventory (InvenTree), game-backend (Nakama), skill-ratings (OpenSkill), money, currency-js, locale-formatting, search-engine, cache, barcode-generator, qr-generator, pdf-builder, templates, file-storage, push-notifications (ntfy), input-validation, access-control (Casbin), auth-tokens, ids, python-slugify, dates, spreadsheets.
- **9 tables** — mk_vendors, mk_products, mk_orders, mk_ledger, mk_loyalty, mk_returns, mk_games, mk_audit, mk_notifications.
- **8 flows** — mkOnboardVendor, mkListProduct, mkCheckout, mkLoyalty, mkGameMatch, mkReturn, mkInvoiceExport, mkSearch.

Money rule: integer cents in tables is the single source of truth; money vs currency-js vs ledger vs invoice PDF vs XLSX must agree to the cent.

## Run the journey
Open the page, click "Run the full journey", or run steps in any order — buying the last unit twice and returning twice surface the server's guard refusals with latencies.

The page calls ViRit with a scoped client key limited to these flows. Findings: [findings.md](findings.md).

## Status (Dec 20, 2026)
Frontend ready with `__CLIENT_KEY__` and `__STACK_ID__` placeholders. Stack creation requires Joel's signed-in account (API build keys cannot create stacks — verified 403 on Program 3). See build log for exact next steps.
