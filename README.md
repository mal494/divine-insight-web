# Divine Insight — Web

The **Web** branch of the Divine Insight platform: a browser tarot-reading site
built with [TanStack Start](https://tanstack.com/start) (React 19 + Vite 7 +
Tailwind 4), served on **port 3000**.

Card data comes from [Divine Insight Core](https://github.com/mal494/divine-insight-core)
— this repo never edits card copy directly. See `CORE.md` for the pinned-version
rules.

Paid one-time readings and the Divine Insight Pro subscription scaffold are
different systems. Production hides Pro and ignores the dev `localStorage`
flag. See `PAYMENTS.md` before changing a gate, a price, or a Stripe call.

## Prerequisites

- [Bun](https://bun.sh) ≥ 1.1 (`bun --version`)
- Node is optional — Bun ships its own runtime; `node` only matters if you use
  `node scripts/generate-deck.mjs` explicitly (Bun can run it too:
  `bun scripts/generate-deck.mjs`).

## Quick start

```bash
cd divine-insight-web
bun install          # installs deps (also done automatically by publish.sh)
bun run dev          # dev server on http://localhost:3000
```

## Common commands

| Task | Command |
|------|---------|
| Dev server (HMR) | `bun run dev` → http://localhost:3000 |
| Production build | `bun run build` → emits `dist/client` + `dist/server` |
| Serve the built site | `bun run start` (requires `bun run build` first) |
| Build + serve (deploy) | `bun run publish` → `publish.sh` |
| Deploy to Vercel | `bun run go-live` → `go-live.sh` (needs `VERCEL_TOKEN`) |
| Format | `bun run format` (Prettier, `--write .`) |
| Type-check | `bun run typecheck` |
| Unit tests | `bun run test` (Vitest, once) |
| Watch tests | `bun run test:watch` |

## Checks

`bun run typecheck` runs `tsr generate` and then `tsc --noEmit -p tsconfig.typecheck.json`. That project includes `src/**/*.ts` and `src/**/*.tsx` except `src/routes/api/**/*.ts`, so a green type-check does not cover the API route files. `bunx tsc --noEmit` is not the CI command: it skips route-tree generation and uses the default project.

`bun run test` runs Vitest once over `src/lib/__tests__/`:

| File | What it locks |
| --- | --- |
| `entitlement.test.ts` | `resolveEntitlementFromOrders`: a paid order with credits wins over a spent paid order (`unlocked`); only spent paid orders are `spent`; a pending order is `awaiting-payment`; any other status is `locked` |
| `orders.test.ts` | `markPaid`: a repeated Stripe event id returns `duplicate` and keeps the first payment intent and session; a charged amount that is not the SKU price returns `amount-mismatch` and leaves the order `pending`; an order id this server never created returns `unknown-order` |
| `stripe-signature.test.ts` | `verifyStripeSignature`: a valid `v1` signature, any matching `v1` candidate while a secret is rotating, a timestamp more than 300 seconds off (`timestamp`), a bad signature (`mismatch`), and a header with no `t=` (`malformed`) |

`.github/workflows/ci.yml` runs on pull requests and on pushes to `main`. The job uses Node 22, `npm ci` (so `package-lock.json` is the CI lockfile; `bun.lock` is not), then `npm run typecheck`, `npm run test`, and `npm run build`. The `ci` script in `package.json` calls `npm run` for those three steps, so it needs npm on `PATH` even when you start it with Bun.

> **Note:** `publish.sh` / `go-live.sh` / `serve.ts` assume a Linux-style sandbox
> (`bash`, `setsid`, `lsof`, `sudo`, `curl`). On a plain Windows shell use
> `bun run dev` / `bun run build` instead — the sandbox-only takeover logic in
> `serve.ts` won't run outside that environment.

## Vercel

`vercel.json` sets the project build command to `bash ./build-vercel.sh`.
`bun run go-live` runs that script, then `vercel deploy --prebuilt`.

`build-vercel.sh` does three things:

1. `bun install` and `bun run build` (Vite emits `dist/client` and `dist/server`).
2. Copies `dist/client` to `.vercel/output/static` and deletes `index.html`
   there, so `/` is rendered by SSR rather than a static shell.
3. Bundles `vercel-entry.ts` into
   `.vercel/output/functions/render.func/index.mjs` (Node.js 22.x). Every other
   path falls through to that function (`config.json` route `/(.*) → /render`).

TanStack Start's server entry dynamic-imports its own chunks. The script
inlines those into one file so Vercel does not have to trace them.

## Environment variables

None are required to build or run the dev server. These matter at deploy time:

| Variable | Required by | Purpose |
|----------|-------------|---------|
| `VERCEL_TOKEN` | `bun run go-live` | Vercel deploy token (collected from the owner) |
| `DATABASE_URL` | runtime queries via `src/db.ts` | Neon Postgres connection string — resolved lazily, so the site builds & serves without it; only actual queries throw |
| `STRIPE_WEBHOOK_SECRET` | `/api/stripe-webhook` | Stripe signing secret (`whsec_...`). Required for paid orders to flip to `paid` |
| `RESEND_API_KEY` + `GIFT_FROM_EMAIL` | gift emails via `src/lib/gift-email.ts` | Required to send Gift Reading claim emails |
| `PUBLIC_SITE_URL` | gift claim-link builder | Optional origin override for `/claim/<token>` links in email |
| `SITE_URL` | optional, og:url/og:image/canonical tags | The real production origin. Falls back to `VERCEL_PROJECT_PRODUCTION_URL` on Vercel, then to a relative path. **Never hardcode a sandbox domain here** |
| `GEMINI_API_KEY` | `/api/gemini/v1beta/models/{model}:{operation}` | Server-only Gemini API key used by the proxy |
| `GEMINI_PROXY_APP_TOKEN` | Gemini proxy auth gate | Shared app token expected in the `x-divine-app-token` request header |
| `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` (preferred), or `KV_REST_API_URL` + `KV_REST_API_TOKEN` (Vercel Upstash integration defaults) | Gemini proxy durable limiter | Shared Redis limiter backend for Vercel/serverless instances |
| `GEMINI_ALLOWED_OPERATIONS` | Gemini proxy allow-list | Comma-separated operation allow-list (`generateContent` by default) |
| `GEMINI_ALLOWED_MODELS` | Gemini proxy allow-list | Optional comma-separated model allow-list (empty = any model) |
| `GEMINI_PROXY_MAX_REQUEST_BYTES` | Gemini proxy payload guard | Max JSON payload bytes (default `65536`) |
| `GEMINI_PROXY_RATE_LIMIT_MAX` | Gemini proxy limiter | Max requests per window (default `20`) |
| `GEMINI_PROXY_RATE_LIMIT_WINDOW_MS` | Gemini proxy limiter | Window size in ms (default `60000`) |
| `GEMINI_PROXY_RATE_LIMIT_PREFIX` | Gemini proxy limiter | Optional Redis key namespace (`gemini-proxy:v1` default) |
| `VERCEL_SCOPE` / `VERCEL_TEAM_ID` / `VERCEL_PROJECT_NAME` | optional | Overrides for `go-live.sh` team/project resolution |

`go-live.sh` fails fast when `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, or
`GIFT_FROM_EMAIL` is missing, and passes them to Vercel with `-e` so a deploy
cannot silently go out without payment/gift-email configuration. `DATABASE_URL`
is forwarded the same way when it is set. A local `.env` is not read by the
deploy; export the variables in the shell that runs `bun run go-live`.

Pro does not read an env var. Its publishable key and price id are the
placeholder constants in `src/lib/stripe-checkout.ts`.

Create a local `.env` (gitignored) if you need any of these during development:

```bash
cp .env.example .env   # if present; otherwise create .env manually
```

## Accounts (magic link sign-in)

Better Auth with email magic links only (no passwords). Users, sessions, hashed
15-minute tokens and the rate limiter live in Neon Postgres (`pg` Pool on the
pooled `DATABASE_URL`, `attachDatabasePool`). Emails link to `/auth/confirm`, a
page with a single button that POSTs to `/api/auth-confirm`, so link scanners
can't burn the token. Sign-in page: `/signin`. Emails go through Resend
(`RESEND_API_KEY`, `GIFT_FROM_EMAIL`).

Env vars: `BETTER_AUTH_SECRET`, `DATABASE_URL` (pooled), `BETTER_AUTH_URL`.

Migration (run before deploying, against each Neon branch, using the unpooled URL):

```sh
psql "$DATABASE_URL_UNPOOLED" -f migrations/0001_pro_auth.sql
```

`hasPro(userId)` in `src/lib/auth/entitlements.ts` reads the `entitlements`
table. Nothing writes to it yet, so it returns false; Pro stays hidden.
Node 22 is pinned (`engines`, `.nvmrc`).

## Gemini proxy contract (Android)

Endpoint:

- `POST /api/gemini/v1beta/models/{model}:{operation}`
- Currently allowed operation defaults to `generateContent`

Required request headers:

- `content-type: application/json`
- `x-divine-app-token: <GEMINI_PROXY_APP_TOKEN>`

Behavior:

- Proxy forwards the JSON body to Gemini using server-side `GEMINI_API_KEY`
- Requests are rate limited per `token + client IP`
- In production, a durable Redis limiter is required (`UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN`, or Vercel Upstash integration defaults `KV_REST_API_URL` + `KV_REST_API_TOKEN`); the endpoint fails closed when missing
- In local dev/test (`NODE_ENV != production`), it safely falls back to an in-memory limiter

Error contract:

- `401 {"error":"unauthorized"}`: missing or wrong `x-divine-app-token`
- `429 {"error":"rate_limited","retryAfterSeconds":<n>}` (+ `retry-after` header): over limit
- `503 {"error":"gemini_proxy_not_configured"}`: missing `GEMINI_API_KEY`
- `503 {"error":"gemini_proxy_auth_not_configured"}`: missing `GEMINI_PROXY_APP_TOKEN`
- `503 {"error":"gemini_proxy_rate_limit_not_configured"}`: production limiter backend missing/unavailable
- `403 {"error":"operation_not_allowed"}` / `{"error":"model_not_allowed"}`: blocked by allow-list
- `415 {"error":"unsupported_media_type"}`: non-JSON body
- `413 {"error":"payload_too_large"}`: payload exceeds configured max size
- `400 {"error":"invalid_model_or_operation"}` / `{"error":"invalid_json"}`: invalid route/body input

### Security tradeoffs and upgrade path

`x-divine-app-token` is the most practical immediate control for Android integration and server-side fail-closed behavior, but a shared secret embedded in an app can be extracted by a determined attacker. That is why the proxy also enforces shared, durable rate limits and strict operation/model allow-lists.

Planned hardening path: add an attestation layer (Play Integrity) and/or per-request signatures (device or app-instance key) so possession of a static token alone is insufficient.

## Project layout

```
src/
  routes/
    __root.tsx     # HTML shell: <head>, fonts, canonical/og tags, SubscriptionProvider
    index.tsx      # the landing page ("/")
    api/           # checkout, stripe-webhook, order, reading
  components/      # card-face, reading-panel, pricing, PremiumGate, Journal, …
  context/
    SubscriptionContext.tsx  # Pro flag; production always off, dev localStorage only
  data/
    deck.generated.ts   # GENERATED — do not hand-edit (see CORE.md)
    deck.ts             # deck accessors
    artwork.ts          # which card ids have real artwork (all 78)
  lib/             # analytics, payments, orders, stripe-checkout, random, synthesis
  styles/app.css   # Tailwind entrypoint + base styles
  db.ts            # Neon serverless Postgres helper (server-only)
scripts/
  generate-deck.mjs     # rebuilds src/data/deck.generated.ts from Core
  deck-presentation.json# hand-maintained glyphs + numerology notes
public/
  cards/           # 78 card artworks (.webp)
  hero/            # hero image used for og:image
site.json          # { "businessName": "…" } — read at request time
vite.config.ts     # dev server on 0.0.0.0:3000
```

## Adding a page

Create a new file under `src/routes/` — e.g. `about.tsx` becomes `/about`.
Files are routes; the router tree (`src/routeTree.gen.ts`) is generated
automatically (it's gitignored).

## Regenerating the deck

The dataset is fetched from Core at the tag in `core.version`:

```bash
bun scripts/generate-deck.mjs
```

It fails loudly on a wrong card count, duplicate id, or a card missing meaning,
keywords, glyph or numerology note. Never hand-edit
`src/data/deck.generated.ts` — see `CORE.md` for the full rules.

## How a reading is composed

Draws run in click handlers. The first render has no shuffled cards, so server
HTML stays stable. `shuffle` in `src/lib/random.ts` copies the deck and runs
Fisher–Yates with `crypto.getRandomValues` and rejection sampling, so every
order is equally likely. It uses `Math.random` only when Web Crypto is
missing. Every web draw is upright: `TarotCard` has no reversed flag.

| Surface | What is drawn | Copy | What is stored |
| --- | --- | --- | --- |
| Past · Present · Future (`#reading`) | First 3 cards of a shuffle of `DECK` | `synthesizeReading` | Nothing. The section is inside `PremiumGate`, and the hero button renders only while `isPremium` is true. It does not call `recordReading`. |
| Card of the Day | One Major Arcana card for the UTC date | First sentence of `meaning` (through `". "`, or the whole string) | Nothing. Same card for every visitor that day. |
| Single Insight | `shuffle(DECK)[0]` | `singleCardLine(card)` | One credit via `POST /api/reading` after the flip |
| Extended Reading | First 5 cards. Positions come from `SPREAD_POSITIONS[5]` | `synthesizeReading` | One credit the same way. A `readingBundle` order unlocks this draw too |
| Gift section (buyer, `#gift-reading`) | `shuffle(DECK)[0]` | `singleCardLine(card)` | One credit via `POST /api/reading` |
| `/claim/$token` | `shuffle(DECK)[0]` on the first turn | `singleCardLine` at turn time | The claim POST. A later visit shows the saved card id and line |

The question box on the three-card and Extended draws is copied into
`drawnQuestion` when the shuffle starts. Later edits do not change the
summary. `synthesizeReading` uses that string for wording only: weights,
element scores, and the root number stay card-driven. `questionTopic` drops
leading question words and keeps at most 8 words. Single Insight stores the
typed question on the payload and calls `singleCardLine(card)` with no
question, so the sentence on screen does not quote it. Gift and claim take
no question.

`synthesizeReading` returns null unless the array length is exactly 3, 4, or
5. The four-card row exists in `SPREAD_POSITIONS` and has no UI caller.

| Count | Positions and weights |
| --- | --- |
| 3 | Past 1.0 · Present 1.5 · Future 1.0 |
| 4 | Foundation 1.0 · Current path 1.2 · Hidden influence 1.5 · Outcome 1.2 |
| 5 | Foundation 1.0 · Current path 1.2 · Hidden influence 1.5 · Near future 1.2 · Outcome 0.8 |

Card weight is 2.0 when the id is in `MAJOR_ARCANA`, 1.5 when the id matches
`^(page|knight|queen|king)-of-`, and 1.0 otherwise. Element score is the sum
of `cardWeight × positionWeight`. Only the strings `Fire`, `Water`, `Air`,
and `Earth` score. A tie, or a total of zero, sets `dominantElement` to null
and uses the balanced element line. On the generated deck every card is one
of those four: minors take the suit element (`Wands` Fire, `Cups` Water,
`Swords` Air, `Pentacles` Earth), and majors keep Core's element.

The root number is the digital root of the sum of `numerology.value` across
the spread. Zero stays 0. Any other total becomes `((n - 1) % 9) + 1`. Those
values are Core `number`s (0–21 for majors, 1–14 for minors), summed before
the reduction. The three-card "heart" sentence always names slot 2 as
Present. The 4- and 5-card sentence names the position with the strictly
highest weight, and an equal weight keeps the earlier card. `ReadingPanel`
prints the optional intro, then heart, arcana, element, root, and closing.

Card of the Day hashes the UTC `YYYY-MM-DD` with FNV-1a, draws one
mulberry32 value, and indexes `MAJOR_ARCANA`. The date is captured once in
`useMemo` with empty dependencies, so it stays put until that component
instance remounts.

`recordReading` (`src/lib/entitlement.ts`) returns without a request when it
has no order id. The UI sets its "already stored" guard before the response
arrives, keyed by card id (Single Insight and the buyer gift) or by the
joined card ids (Extended). A failed `POST /api/reading` leaves the cards on
screen and is not retried for that same key. The route rejects a body over
64 KiB with `413`. See `PAYMENTS.md` for the 402 when the order is unpaid or
out of credits.

The buyer gift draw and the claim page are two shuffles. The claim POST
burns the token, then sets credits to `greatest(credits - 1, 0)`, including
when the buyer section already spent the credit. The webhook emails
`/claim/<token>` only on the first `applied` transition, and only when
`recipientEmail` is set. The note at the top of
`src/components/gift-reading.tsx` matches that path.

## Styling / formatting

Prettier is wired up (`bun run format`). The repo currently uses LF line
endings; Windows checkouts with `core.autocrlf=true` may show a large
format-only diff after `bun run format` — that's expected, review with
`git diff --ignore-cr-at-eol`.
