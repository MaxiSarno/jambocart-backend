# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

JamboCart backend — an Express 5 API that powers a "smart payment method selector"
for African e-commerce checkouts. Given a checkout context (country, currency,
device, amount, customer history), it ranks the available payment methods
(M-PESA, Visa, Lipa Later, SWIFT, etc.) by a multi-signal scoring engine and
explains each ranking with human-readable reasons.

This repo is the backend half of the JamboCart project; a separate Next.js
frontend (port 3000) consumes this API. `CORS_ORIGIN` defaults to
`http://localhost:3000` to match it.

## Commands

```bash
npm install                # install dependencies (node_modules is gitignored)
npm run dev                 # start with nodemon (auto-reload), port 4000
npm start                    # start once with node
npm test                     # run full Jest suite (--runInBand)
npm test -- tests/ranker.test.js          # run a single test file
npm test -- -t "Signal 1"                  # run tests matching a name pattern
node scripts/generateTransactions.js       # regenerate data/transactions.js
```

Environment variables (see `.env.example`): `PORT` (default 4000),
`CORS_ORIGIN` (default `http://localhost:3000`).

## Architecture

```
src/index.js        → entry point, starts the HTTP server
src/app.js          → Express app: cors, json body parsing, /health, mounts /api routes
routes/payments.js  → all /api/* route handlers
engine/ranker.js    → core ranking/scoring engine (pure functions, no I/O)
data/paymentMethods.js → static catalogue of 12 payment methods
data/transactions.js   → auto-generated mock transaction history (do not hand-edit)
scripts/generateTransactions.js → regenerates data/transactions.js (150 records)
tests/              → Jest + Supertest tests
```

### Routes (`routes/payments.js`)

- `GET /api/methods` — returns the full payment method catalogue.
- `POST /api/rank` — required body fields: `country`, `currency`, `deviceType`,
  `amountUSD`; optional: `isReturning`, `previousMethodId`, `customerAge`,
  `boosts`. Returns `{ ranked, context }` from `rankPaymentMethods`.
- `GET /api/analytics` — computes admin-dashboard stats (signal performance,
  per-country top methods, overall stats, per-method approval/volume/trend)
  derived entirely from `data/transactions.js`.

### Ranking engine (`engine/ranker.js`)

`rankPaymentMethods(context)` is the heart of the system. For each payment
method it runs a series of independent **signal** functions, each returning
either `null` (method is excluded entirely) or `{ points, reasons }`:

1. **Geographic** (`signalGeographic`) — excludes methods whose `countries`/
   `currencies` don't match (unless the method lists `'*'`); +15 bonus for
   card methods outside `AFRICAN_COUNTRIES` (KE, UG, TZ, GH, CM).
2. **History** (`signalHistory`) — +50 if `previousMethodId` matches; +15 if
   the method has >10 approved transactions in-country (looked up from
   `data/transactions.js`).
3. **Device** (`signalDevice`) — +20 for `popularOnMobile` methods on mobile;
   +10 for card methods on desktop.
4. **Amount fit** (`signalAmount`) — excludes methods outside
   `minAmount`/`maxAmount`; +25 for BNPL on amounts ≥ $100 (additional +10 if
   `customerAge === '18-25'`); +10 for mobile_money/wallet under $50.
5. **Speed** (`signalSpeed`) — −20 if `avgProcessingSeconds > 3600` and
   amount < $1000; +5 if `avgProcessingSeconds <= 10`.
6. **Auth rate** (`signalAuthRate`) — `Math.round((authRate - 0.70) * 100)`,
   floored at 0.

Scores from all signals are summed; `context.boosts[methodId]` can then add a
merchant-controlled adjustment, or the string `'suppressed'` to drop the
method entirely. Final results are sorted by score descending, given a
sequential `rank`, and a `confidence = min(100, round(score / 120 * 100))`.

When adding a new signal: write it as a pure function returning
`{ points, reasons }` (or `null` to exclude), wire it into the loop in
`rankPaymentMethods`, and add its sums/reasons to `score`/`reasons`. Update
`tests/ranker.test.js` and, if it should appear on the admin dashboard, the
`signalPerformance` block in `routes/payments.js`'s `/api/analytics` handler
(which independently re-derives each signal's historical contribution from
`data/transactions.js`).

### Mock data

`data/paymentMethods.js` is the static source of truth for method metadata
(eligibility ranges, auth rates, processing speed, mobile affinity).
`data/transactions.js` is generated output — regenerate via
`node scripts/generateTransactions.js` rather than editing by hand; the
generator's `AUTH_RATE`/`METHODS_BY_COUNTRY`/`MOBILE_WEIGHT` tables should stay
in sync with `data/paymentMethods.js`.

## Testing

- `tests/ranker.test.js` — unit tests for each scoring signal in isolation,
  asserting exact point deltas (e.g. "+15 for international card bonus").
- `tests/api.test.js` — Supertest integration tests for `/health`,
  `/api/methods`, `/api/rank` (validation, defaults, ordering).
- `tests/analytics.test.js` — Supertest integration tests for
  `/api/analytics` response shape and value ranges.

When changing scoring logic, prefer adding a targeted unit test in
`ranker.test.js` that isolates the new signal by holding all other context
fields constant (see existing tests for the pattern of comparing two contexts
that differ in only one field).
