# Evidence and coverage

## Result matrix

| Check | Initial workspace | Reference patch | Alternative patch | Log |
| --- | --- | --- | --- | --- |
| Visible tests (5) | 2 pass / 3 fail | 5 pass / 0 fail | 5 pass / 0 fail | `visible-*.log` |
| Independent Node verifier (14) | 5 pass / 9 fail | 14 pass / 0 fail | 14 pass / 0 fail | `verifier-*.log` |
| Browser E2E (date/load-more/retry) | fails at date assertion | pass | pass | `browser-*.log` |

Environment: `environment.txt`. Browser screenshots: `browser-reference.png`, `browser-alt.png`.

## Acceptance-criteria coverage

1. **Complete task package** — `instruction.md`, `workspace/`, `solution/reference.patch` and
   `solution/alt.patch`, `verifier/`; README, license and provenance present.
2. **Environment runs independently and reproducibly** — Node.js 20+ (tested 24.17.0), Next.js 16.5.3,
   React 19.3.1; `npm install`, `npm run build`, `next start`, and `npm test` documented; fixed seed
   and ephemeral ports; logs show commands and exit codes. No cloud account or external service is
   needed after npm dependencies are installed. The verifier uses a production build (`next start`).
3. **Verifier independently designed and covers function/regression/interaction** —
   `verifier/api.test.mjs` (HTTP through Next.js, 8 timezones, validation, pagination, idempotency,
   concurrency, auth/cancel regression), `verifier/handler.test.mjs` (direct handler invocation),
   `verifier/client.test.mjs` (query/headers/error handling), `verifier/e2e/browser_test.py`
   (React/Next browser interaction).
4. **Incomplete/evasive implementations fail; different correct implementations pass** —
   `frozen-hashes.json` protects `lib/store.mjs` and `data/seed.mjs`; handler-level and browser-level
   checks prevent route-adapter-only or front-end-only fixes; tests assert public behavior;
   `reference` and `alt` differ in timezone calculation, cursor encoding, mutex and idempotency
   storage and both pass 14/14 and the browser E2E.
5. **Sources and authorization** — `PROVENANCE.md`, `LICENSE`, `LICENSE-CONTENT.md`; all task content
   and data are original; no real customer/personal data or live credentials. Next.js/React are
   declared MIT runtime dependencies; Playwright is optional and Apache-2.0.

## Individual checks in the 14-test Node suite

`api.test.mjs`:

- health endpoint and Next.js page
- services search/sort regression
- local-date filtering for `Asia/Shanghai`, `America/New_York`, `Europe/Berlin`, `Asia/Kolkata`,
  `Pacific/Auckland`, `America/St_Johns`, `Pacific/Chatham`, `UTC`
- validation of date/timezone/limit/service
- complete cursor pagination, invalid and cross-query cursor
- Idempotency-Key missing/replay/reuse/different-key/unauthorized cases
- same-key concurrent booking and different-key racing booking
- auth, user isolation, cancel ownership, idempotent cancel, slot release

`handler.test.mjs`:

- direct handler timezone filter
- direct handler cursor pagination
- direct handler Idempotency-Key behavior

`client.test.mjs`:

- date remains the selected local date; cursor/tz/limit forwarded (child process `TZ=Asia/Shanghai`)
- booking headers include auth and Idempotency-Key
- API error propagation

The initial workspace fails 9 of these 14 tests and fails the browser date assertion; the reference and
alternative patches pass all 14 and the browser E2E.
