AVANITAXX STORIES — Wallet Sandbox Bundle

Saklaw
- Top-up through PayPal Sandbox, with server-side capture verification and one-time coin credit.
- Withdrawal request through existing `author_payout_requests`, with server-side balance validation and reservation allocations.
- GCash/PayPal withdrawal requests are **manual-review requests**. This bundle does not automatically transfer funds.
- Only `index.html` wallet function was replaced in the supplied `index(2).html`; other page sections were copied unchanged.
- Existing four Edge Functions are not modified.

Important before deployment
1. Gumawa ng backup ng live `index.html` at database.
2. The `coin_packages` audit previously showed no rows. The dropdown will remain empty until active packages exist. `OPTIONAL_coin_packages_seed.sql` contains the four package values (50/100/250/500 coins at PHP 5/10/25/50); run it **only after confirming those prices**.
3. PayPal account must be configured to receive PHP. PayPal supports PHP, but payment receiving preferences/account configuration can affect whether funds are accepted or remain pending. Official reference: https://developer.paypal.com/reference/currency-codes/.
4. Do not put PayPal Client Secret or Supabase service-role key in `index.html` or GitHub.

Deployment order

A. Database
1. Supabase Dashboard → SQL Editor → New query.
2. Open and run `supabase/migrations/20261221_wallet_secure_flows.sql`.
3. Check the result is successful. Do not run the optional seed file until the package prices are approved.

B. Edge Functions
Deploy these four new functions; do not delete or edit `feedback-report`, `index-ts`, `send-push`, or `share`:
- `paypal-create-order`
- `paypal-capture-order`
- `paypal-webhook`
- `wallet-withdrawal`

Using Supabase CLI from the project root:

```bash
supabase functions deploy paypal-create-order
supabase functions deploy paypal-capture-order
supabase functions deploy paypal-webhook --no-verify-jwt
supabase functions deploy wallet-withdrawal
```

The supplied `supabase/config.toml` sets JWT verification on for user functions and off only for the PayPal webhook.

C. Function secrets
The user already confirmed `PAYPAL_CLIENT_ID` and `PAYPAL_CLIENT_SECRET` are saved as Sandbox credentials. Supabase Edge Functions also provide `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY` in the project runtime. Do not expose the service role key.

After deploying `paypal-webhook`:
1. In PayPal Developer Dashboard, open the Sandbox app and add a webhook.
2. Webhook URL: `https://uqhbosgeqcpdehuhsnjk.supabase.co/functions/v1/paypal-webhook`
3. Subscribe to `PAYMENT.CAPTURE.COMPLETED`.
4. Copy the webhook ID (not the webhook URL) and add it to Supabase Edge Function Secrets as `PAYPAL_WEBHOOK_ID`.

D. HTML
Use the supplied `index.html` as the test copy first. Test on a preview or staging deployment before replacing the live `index.html`.

Sandbox tests
- Logged-out call to each user function is rejected.
- Active package list loads.
- PayPal order creation returns an approval URL.
- Cancelled payment does not credit coins.
- Completed payment credits exactly the configured package coins.
- Refresh/repeated capture/webhook does not credit twice.
- Wrong amount/currency or order belonging to another user is rejected.
- Withdrawal below PHP 50 is rejected.
- Withdrawal above available earnings is rejected.
- Valid withdrawal creates one `pending` request and allocation rows.
- Rejected/cancelled request releases the reserved amount; pending/approved/processing/paid allocations remain reserved.
- GCash destination must be an 11-digit Philippine mobile number; PayPal destination must be an email.

Withdrawal operations
A submitted withdrawal is a request only. Owner/admin must review it, send the payout manually using an enabled provider, then update `author_payout_requests.status` and `provider_reference` through a trusted admin workflow. Do not manually change `author_earnings.status` as part of this flow; the allocation ledger tracks consumed/reserved earnings and avoids marking a partially paid earning row as fully paid. PayPal Payouts eligibility is not assumed. The user-facing page must not claim an automatic transfer.

Known deployment limitation
This bundle has been statically checked for inline JavaScript syntax. It has **not** been deployed to the user's Supabase project or tested against the actual PayPal Sandbox account/database. End-to-end testing is required before production.

Commit message
`fix: connect creator wallet to verified PayPal top-up and reserved withdrawals`
