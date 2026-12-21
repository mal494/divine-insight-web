# Payments

How a paid reading on Divine Insight actually becomes paid, and what you have
to configure before it works.

## The rule

An order becomes `paid` in exactly one place: `src/routes/api/stripe-webhook.ts`,
after Stripe's signature has been verified. Nothing else in the codebase may
write that status, and the browser is never believed about entitlement - it
holds an order id, and the server says what that id is worth.

Before this, fulfilment was honor-based: the unlock CTA opened a Stripe payment
link and the draw was never gated, so every paid reading was free to anyone who
scrolled past the CTA.

## The flow

1. Visitor clicks a CTA. The browser POSTs `{ sku }` to `/api/checkout` - a SKU
   key, never a price.
2. `/api/checkout` opens a `pending` order, looks the price up in its own table
   (`SKUS` in `src/lib/orders.ts`), and returns the Stripe payment link with
   `?client_reference_id=<order id>` appended.
3. Visitor pays. Stripe POSTs either `checkout.session.completed` (most
   methods) or `checkout.session.async_payment_succeeded` (delayed methods) to
   `/api/stripe-webhook` with that `client_reference_id`.
4. The webhook verifies the signature, checks `amount_total` and the currency
   against the amount and currency stored on that order at checkout, and flips
   the order to `paid`.
5. The section has been polling `/api/order/<id>`; it sees `paid` and unlocks
   the draw.
6. When the cards are down, the page POSTs the reading to `/api/reading`, which
   spends one credit and stores it. The Reading Bundle is simply an order with
   three credits, and it unlocks the Extended Reading.

## One-time SKUs

The browser sends a SKU key. Prices live in `SKUS` in `src/lib/orders.ts` and
are copied onto the order row when checkout opens it. Display copy lives in
`src/lib/payments.ts`.

| SKU | Amount | Credits | `kind` | Unlocks |
| --- | --- | --- | --- | --- |
| `singleInsight` | 299 usd | 1 | `single` | Single Insight |
| `extendedReading` | 999 usd | 1 | `extended` | Extended Reading |
| `readingBundle` | 1999 usd | 3 | `extended` | Extended Reading |
| `giftReading` | 500 usd | 1 | `gift` | Gift section draw |

Tips ($3 / $5 / $10) open `TIP_LINKS` directly. They create no order and unlock
nothing.

## HTTP contract

`POST /api/checkout` body is `{ "sku": "<key>" }`. A gift may also send
`recipientEmail`, `senderName`, and `note`. Those three fields are read only
when `sku` is `giftReading`. Each is trimmed; an empty string is dropped.
`recipientEmail` is cut to 320 characters, `senderName` to 120, and `note` to
2000. Success is `{ "orderId": "<uuid>", "url": "<payment link>?client_reference_id=<uuid>" }`.
Errors: `400 invalid_json`, `400 unknown_sku`, `503 checkout_unavailable`
(including a missing `DATABASE_URL`).

`GET /api/order/<id>` returns `{ status, kind, credits }`. `status` is
`pending`, `paid`, or `void`. A non-uuid or unknown id is `404 not_found`.
`?include=readings` adds the saved payloads only when the order is `paid`.
The response never includes the amount, the currency, or a Stripe id.

`POST /api/reading` body is `{ "orderId", "reading" }`. The reading object is
stored as JSON with no schema check. Success is `{ readingId, creditsLeft }`.
Errors: `413 payload_too_large` when the raw body string is longer than
64×1024, `400 invalid_json`, `400 missing_order`, `400 missing_reading`,
`402 not_entitled` for an unpaid, unknown, or spent order, and
`503 unavailable`.

The browser keeps one order id per SKU in `localStorage` under
`di.order.<sku>`. After checkout it polls `GET /api/order/<id>` every 3
seconds and stops after 20 minutes, or sooner when the order is paid or the
id 404s. A 404 removes that stored id. A paid order with credits left wins
over a spent paid order.

## Gift Readings

A gift is the one SKU with something to deliver, so it has an extra leg:

1. The gift section form can send the recipient's email, the sender's name, and
   an optional note. Checkout stores whichever of those fields arrived.
2. On the first `applied` webhook transition, and only when `recipientEmail`
   is set, the server mints one claim token and emails `/claim/<token>`. A
   gift checked out with no recipient email is still paid and still unlocks
   the buyer gift draw. No token is minted and no email is sent. The pricing
   ladder's Gift Reading button calls checkout with the SKU only, so that
   path stores no recipient. The gift section form is what sends the address.
3. The recipient opens the link, turns one card, and that POST burns the token,
   spends the credit, and stores the reading. The claim page does not read the
   POST result: the card stays on screen even if the POST fails. A later visit
   draws again only when the token is still unclaimed.
4. Re-opening a claimed link shows the same card again rather than drawing a
   new one, so it keeps working as a keepsake.

`GET /api/claim/<token>` returns `{ senderName, note, claimed, reading }` for a
paid gift. The token must be 32 lowercase hex characters. Anything else, an
unknown token, or an unpaid order is `404 not_found`. `POST` body is
`{ "reading" }`. Success is `{ "ok": true }`. A second claim is
`409 already_claimed`. The POST burns the token before it decrements credits.

The token is the recipient's only credential - no account, no sign-in. It is
128 bits of randomness and is not derivable from the order id.

Email delivery failures are logged, never thrown. The payment is already good
by that point, and a non-2xx would make Stripe retry the charge event for days
over an email problem.

## What you have to set up

| Variable | Where it comes from |
| --- | --- |
| `DATABASE_URL` | Already handled - the Neon database card injects it. Re-run `bun run go-live` after connecting so production picks it up. |
| `STRIPE_WEBHOOK_SECRET` | Stripe Dashboard, Developers, Webhooks, your endpoint, Signing secret (`whsec_...`). |
| `RESEND_API_KEY` | Resend dashboard. Only needed for Gift Readings. |
| `GIFT_FROM_EMAIL` | A sender verified in Resend, e.g. `Divine Insight <readings@yourdomain>`. |
| `PUBLIC_SITE_URL` | Optional. The origin used to build claim links; falls back to the request's own origin. |

`go-live.sh` now fails fast if `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, or
`GIFT_FROM_EMAIL` is missing, and injects those values into the deployment with
`-e` so production deploys cannot silently omit payment/email secrets.

Without `STRIPE_WEBHOOK_SECRET` the webhook refuses every request, which means
no order ever becomes paid. That is the intended failure direction: a
misconfigured site sells nothing rather than giving everything away.

Without `RESEND_API_KEY` and `GIFT_FROM_EMAIL`, gift orders still complete and
are still claimable - the email just never goes out, and the failure is logged.
Set both before selling gifts.

**A webhook endpoint in Stripe**

- URL: `https://<your site>/api/stripe-webhook`
- Events:
  - `checkout.session.completed`
  - `checkout.session.async_payment_succeeded`

**Payment links**

The four links in `src/lib/payments.ts` are Stripe Payment Links. Appending
`?client_reference_id=<uuid>` works on them out of the box - no dashboard change
needed. Just do not edit a link's price in the dashboard without updating
`SKUS`, because the webhook compares the two and refuses to fulfil on a
mismatch.

## Testing it

```sh
stripe listen --forward-to localhost:3000/api/stripe-webhook
stripe trigger checkout.session.completed
stripe trigger checkout.session.async_payment_succeeded
```

`stripe listen` prints its own `whsec_...` - use that one locally.

End to end: open a reading, click the CTA, and pay with the
`4242 4242 4242 4242` test card. The draw should unlock on its own within a few
seconds of the receipt, without a refresh.

To check the gate actually holds, open `/api/order/<a made-up uuid>` - it must
answer 404, and `/api/reading` with that id must answer 402. `/claim/<junk>`
must show the expired-link page.

### Unit tests

`bun run test` covers the fulfilment decisions without Stripe or Postgres. See the table in `README.md`. The cases that matter here:

- `markPaid` is idempotent on `stripe_events`. A second delivery of the same event id does not overwrite the stored payment intent.
- A charged amount that disagrees with the order row's captured `amountCents` returns `amount-mismatch` and leaves the order `pending`. A currency that disagrees returns `currency-mismatch`.
- `verifyStripeSignature` rejects timestamps more than 300 seconds from `now`, and accepts any `v1` candidate that matches during secret rotation.

These tests mock `~/db`. They do not boot the dev server or hit `/api/stripe-webhook`.

## Database

Four tables, created on first use (this template has no migration runner, so
the schema bootstraps itself):

- `orders` - one row per checkout attempt, with status and remaining credits
- `readings` - every stored reading, keyed to its order (this is the journal)
- `stripe_events` - applied webhook event ids, so a Stripe retry is a no-op
- `gift_claims` - single-use claim tokens for Gift Readings

## Divine Insight Pro

Pro is a separate $5/month subscription **scaffold**. It is not a key in
`SKUS`, and `/api/stripe-webhook` does not grant it. The one-time ladder above
is unchanged.

### What the UI gates

Pro surfaces are hidden, not blurred. `PremiumGate` returns `null` while
`loading` is true or `isPremium` is false, so free visitors do not get the
gated markup at all.

| Surface | What a free visitor sees |
| --- | --- |
| Three-card Past / Present / Future (`#reading`) | Hidden. `PremiumGate` does not mount the section. |
| Journal tab | Hidden. The tab renders only when `isPremium` is true, and the panel is still wrapped in `PremiumGate`. The list is the hardcoded `SAMPLE_ENTRIES` in `src/components/Journal.tsx`. |
| Hero | Two links: **See today's free card** (`#daily-card`) and **Browse paid readings** (`#paid-readings`). The three-card draw control is not shown. |
| Card of the Day | Always visible. Its CTA goes to `#paid-readings`. |
| Extended tab | Not wrapped in `PremiumGate`. `useEntitlement("extendedReading")` still unlocks a paid one-time reading, and a `readingBundle` order unlocks that draw too. |
| Pricing, Single Insight, Gift, tips, All Cards | Unchanged one-time SKU flow. No Pro upgrade copy. |

The Celtic Cross and 1-to-5 vector scoring screens are not built. The Extended
tab is still the five-card spread in `src/components/extended-reading.tsx`.

### Where the flag lives

`SubscriptionProvider` (`src/context/SubscriptionContext.tsx`) wraps the app
from `src/routes/__root.tsx`.

- Production builds never read `localStorage`. `verifyPremiumStatus` returns
  false, and `setIsPremium` / `togglePremium` leave the flag off.
- In `import.meta.env.DEV` only, the flag is `localStorage["di.subscription.isPremium"] === "true"`.
  During SSR (`window` is missing) it is false.
- `PremiumDevToggle` renders only in dev (bottom-right **Pro: On / Off**).
  Checkout does not call `setIsPremium`.

Setting the localStorage key in a production build does nothing. Pro is not
access control and it is not for sale on the site.

### Checkout scaffold

`src/lib/stripe-checkout.ts` still exports `redirectToProCheckout`, which loads
Stripe.js with the placeholder key `pk_test_placeholder_divine_insight_pro`,
logs `price_placeholder_divine_insight_pro_monthly`, and alerts instead of
creating a Checkout Session. Nothing in the UI calls it. Do not create
Sessions with the publishable key alone.

A real Pro subscription needs its own server check. The existing webhook only
fulfils rows in `SKUS`.

### Trying the gate locally

```sh
bun run dev
```

Use **Pro: On** in the corner to preview the three-card section and Journal.
The choice persists in this browser under `di.subscription.isPremium` for dev
builds only. A production build has no toggle and no upgrade button.

## Still to do

- Readings are composed client-side and posted back, so the server decides
  *access* while the client decides *when a credit is spent*. Worst case a
  visitor under-spends their own credits. Closing it means generating readings
  server-side, which is a much larger refactor.
- The Journal tab is a Pro-gated preview of sample entries. Stored readings
  are still only `GET /api/order/<id>?include=readings`.
- Tips stay honor-based on purpose. A tip unlocks nothing, so there is nothing
  to verify.
- Pro is hidden in production and is not sold. The dev toggle is the only way
  to preview it. It does not write `orders`.

## Pro subscription (P3)

Server-created Stripe Checkout (subscription mode) via `POST /api/pro/checkout`
and Customer Portal via `POST /api/pro/portal` (both require a signed-in user).
Entitlements are written only by `POST /api/stripe-subscription-webhook`
(own signing secret, `STRIPE_PRO_WEBHOOK_SECRET`), which handles
`checkout.session.completed` (mode=subscription), `customer.subscription.created|updated|deleted`,
`invoice.paid` and `invoice.payment_failed`, dedupes by event id, and re-fetches the
subscription from Stripe. Apply `migrations/0002_pro_subscriptions.sql` first.
One-time orders and `/api/stripe-webhook` are unchanged.
