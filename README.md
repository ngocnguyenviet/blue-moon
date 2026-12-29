# BlueMoon

A Vietnamese-language web app for managing residents, charges, and sandbox payments in an apartment building. It supports three roles: **property manager**, **accountant**, and **resident**. Sample data is fictional, and local SMS and payment flows are labeled as simulations.

Built with React, TypeScript, Express, Prisma, and PostgreSQL. One Express service serves both the API and the React build. Sessions are stored in PostgreSQL with an HttpOnly cookie. Session tokens stay out of localStorage.

## Run with the existing local database

The dedicated database lives at `.local/pgdata`. The cluster configuration uses `127.0.0.1` on port **55432**. The local settings are in `.env`, which is excluded from Git. If the database is stopped, open PowerShell in the project directory:

```powershell
& 'C:\Program Files\PostgreSQL\18\bin\pg_ctl.exe' -D "$PWD\.local\pgdata" status
# Run the next line only if the status reports that PostgreSQL is stopped:
& 'C:\Program Files\PostgreSQL\18\bin\pg_ctl.exe' -D "$PWD\.local\pgdata" -l "$PWD\.local\postgres.log" start
npm run build
npm start
```

Open **http://localhost:3000**. Press Ctrl+C to stop the server. On Windows, if `query_engine-windows.dll.node` is locked, stop the Node server before running `prisma generate` or `npm run build`.

The local demo accounts are `manager@bluemoon.local`, `accountant@bluemoon.local`, and `resident@bluemoon.local`. Their shared password is **`BlueMoon2026!`**. These public credentials are for sample data only. Use separate administrator credentials for any public deployment.

## Install from scratch

Requires Node.js 22 or 24 and PostgreSQL. Create a dedicated database named `bluemoon` and use an account with permission to create tables and schemas. Copy `.env.example` to `.env`, set `DATABASE_URL`, and keep `NODE_ENV=development`, `DEMO_MODE=true`, and `APP_URL=http://localhost:3000` for local use. Gmail and VNPAY configuration are optional for local setup.

```powershell
npm ci
npm run db:deploy
npm run db:seed
npm run build
npm start
```

The seed covers 30 apartments and six months from April through September 2026. It includes move-ins and move-outs, vehicles, utilities, partial payments, outstanding balances, and adjustments. An interrupted seed resumes unfinished work. After the `SEED_COMPLETE` audit event, rerunning the seed preserves edited data.

For development, run `npm run dev` and `npm run dev:web` in separate terminals, then open http://localhost:5173. Use either `npm start` or `npm run dev` on port 3000.

## Demo workflows

- Property managers create household accounts and record changes in occupancy, resident counts, and vehicles. New users must change their temporary password and verify their email address.
- Accountants enter rates and meter readings, draft monthly bills, review the calculations, and issue charges with complete data. A missing reading blocks only the corresponding electricity or water charge.
- Residents can view their own household, select a charge, pay it in full or in part, and view receipts and notifications. The local setup uses a simulated checkout. Online payments require VNPAY Sandbox configuration.
- Property managers can make adjustments, write off or restore debt, and void manually entered receipts with a reason. The refund workflow records money returned outside the system and checks the remaining refundable amount on the original receipt.
- Reports support monthly and quarterly views, Excel export, and the browser's print or save-to-PDF feature. Cash receipts use Vietnam local time. Applying a balance does not count as a new receipt. Outstanding balances and receivables reflect the current state of charges in the selected period.

Move-out and parking cancellation dates are excluded from billing. Monthly charges are prorated by the number of days in the month. Electricity and water charges use the difference between meter readings. Each charge is rounded half-up to the nearest đồng after amounts from all intervals are combined. Previous households retain their outstanding balances. A write-off does not count as a payment.

## Testing and source code

```powershell
npm test
npm run build
npm audit
```

`npm test` requires PostgreSQL. Integration tests create a temporary schema named `bm_test_<pid>_<timestamp>`, apply migrations, and remove only that schema when finished. The demo database stays intact. Apps Script tests mock Google services, so they send no email.

- `src/`: user interface and API client. `server/`: authentication, residency, billing, receipts, VNPAY, the outbox, and reports.
- `prisma/`: schema and migrations. `tests/`: business rules, API and database behavior, OTP, signatures, concurrency, and the email bridge.
- `integrations/apps-script/`: Gmail bridge and daily schedule.
- [Requirements](docs/REQUIREMENTS.md), [test traceability](docs/TRACEABILITY.md), [browser QA](docs/BROWSER_QA.md), [implementation status](docs/IMPLEMENTATION_STATUS.md).

The API uses the `/api/v1` prefix: `auth`, `households`, `apartments`, `vehicles`, `readings`, `fees`, `billing-periods/generate`, `charges`, `payments`, `campaigns`, `reports`, `notifications`, `staff`, and `audit`. The server enforces permissions. List endpoints accept `page`, `limit` (1–100), and `search`. Allowed sort fields vary by resource.

## Deployment and assets

The [Render, Neon, Gmail, and VNPAY Sandbox guide](docs/DEPLOYMENT.md) covers online setup. A free Render subdomain is sufficient. External deployment, inbox delivery, and live Sandbox callbacks remain unverified.

The moon and building logo is an original project SVG. The background image is by [Baruk Granda / Unsplash](https://unsplash.com/photos/modern-apartment-building-at-dusk-with-lit-windows-h88Wet8W2hM), is available under the [Unsplash License](https://unsplash.com/license), and is stored in `public/`. The project uses its own logo.

The coursework references are Pr01, Pr03, and C7.6 in `../Slide_md`, along with decisions made with the user. An official grading rubric is pending. `START_PROMPT.md` and the [initial team workflow](docs/AGENT_WORKFLOW.md) document the original setup. Implementation was approved in the project conversation.
