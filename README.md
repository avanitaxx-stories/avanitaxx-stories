AVANITAXX STORIES — MULTI-PACKAGE TOP-UP UPDATE

FILES
- index(5)-topup-live-gcash.html: updated site file based on your uploaded index(5).html. Other site content is preserved.
- database/avanitaxx_topup_live_gcash.sql: SQL seeds the 500 Coins / PHP 50 starter package, creates the private receipt bucket and GCash request table, and installs secure wallet-credit functions. It does not remove other package rows.
- supabase/functions/*: four complete Edge Functions.
- supabase/config.toml: JWT verification enabled for these functions.

ORDER OF WORK
1. Download and keep a backup of your current live index.html.
2. In Supabase SQL Editor, run database/avanitaxx_topup_live_gcash.sql. If any statement errors, stop and send the exact error; do not deploy functions yet.
3. In Supabase Dashboard > Edge Functions, create/deploy these exact function names and paste each matching index.ts: paypal-create-order, paypal-capture-order, gcash-submit-topup, gcash-review-topup.
4. In Edge Function Secrets, set: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, PAYPAL_LIVE_CLIENT_ID, PAYPAL_LIVE_CLIENT_SECRET, PAYPAL_LIVE_BASE_URL=https://api-m.paypal.com, APP_RETURN_URL=https://avanitaxxstories.top Never put service-role or PayPal secrets in HTML or send them in chat.
5. Rotate the PayPal Live Secret previously exposed in chat before using Live. Enter only the newly rotated secret in Supabase Secrets.
6. Deploy the four Edge Functions. Confirm the function names match exactly.
7. Replace the repository root index.html with index(5)-topup-live-gcash.html (rename it to index.html), then commit and deploy. Keep the original backup.
8. Test GCash using a real small payment only after confirming the receiving account; do not approve a request unless the GCash app shows the matching completed payment. Test PayPal Live with a real payment only when ready.

MULTIPLE PACKAGE TIERS
- The package selector reads every active PHP row from public.coin_packages, ordered by sort_order and name.
- PayPal and GCash functions look up the selected package_code on the server and use that row’s own coins and price_minor.
- The selected GCash amount and owner approval confirmation are shown dynamically for each request.
- The SQL seeds only the 500 Coins / PHP 50 starter tier. To add another tier, insert another row into public.coin_packages with a unique code, name, coins, price_minor (centavos), currency=PHP, is_active=true, and sort_order. Do not invent prices; choose your tiers first.

GCASH DETAILS SHOWN TO USERS
Account name: Joaquin Dotdot
GCash number: 09305889940
The amount is displayed dynamically from the selected package.

IMPORTANT
- GCash is manual review: user submits reference + receipt; owner account listed in public.app_owners reviews; only approval credits 500 coins.
- PayPal credits only after the capture endpoint confirms a COMPLETED capture and checks amount, currency, and order reference.
- Both credit paths use row locks and unique idempotency keys to prevent double credit.
- This package has not been deployed or tested against your live Supabase/PayPal credentials.
- Existing withdrawal function is left unchanged; withdrawal processing remains a separate workflow.
