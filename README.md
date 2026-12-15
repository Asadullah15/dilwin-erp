# DILWIN ERP

**Managing Resources. Empowering Lives.**

DILWIN ERP is an all-in-one management system for charitable organisations. It covers donations, payments and expenses, double-entry accounting, social work cases, inventory, projects, volunteers and staff, plus a public website.

| | |
|---|---|
| Stack | Next.js 15 (App Router) · TypeScript · Tailwind CSS 4 · Prisma 6 · PostgreSQL · Recharts · ExcelJS · jsPDF |
| Auth | Server-side sessions in an httpOnly cookie. The token is stored as a SHA-256 hash, and passwords are hashed with scrypt. |
| Money | INR, stored as `Decimal(14,2)`. Anything that has to balance is calculated in integer paise. |

---

## Delivery status

| Phase | Scope | Status |
|---|---|---|
| **1** | Architecture, design system, login, roles and permissions, dashboard, navigation, database | ✅ Done |
| **2** | Donations, donors, payments, expenses, double-entry accounting and financial reports | ✅ Done |
| 3 | Social work cases, beneficiaries, inventory, projects | Database schema ready |
| 4 | Volunteers and staff, reports centre, notification rules, audit log viewer upgrades | Database schema ready |
| 5 | Public website, online donations (Razorpay), final security review, deployment | Database schema ready |

The sidebar only lists modules that work, so there are no dead links. The database schema already covers every phase, so later modules plug in without data migrations of the existing tables.

---

## Quick start (Windows, development)

> ⚠️ **Read this first if the project folder is inside `Documents` or OneDrive.**
> On this PC, Windows Defender's **Controlled folder access** (ransomware protection) blocks `node.exe` from writing inside `Documents`. That makes `npm install` hang and `next build` / `next dev` fail. Fix it one of two ways:
> - **Recommended:** move the project to a folder such as `C:\dev\dilwin-erp`, or
> - allow Node: *Windows Security → Virus & threat protection → Ransomware protection → Allow an app through Controlled folder access → add* `C:\Program Files\nodejs\node.exe`.
>
> OneDrive also struggles with `node_modules` (thousands of files). In this copy, `node_modules` and `.next` are **directory junctions** pointing to `%LOCALAPPDATA%\dilwin-erp\`, so OneDrive does not sync them.

```bash
npm install                 # installs dependencies and generates the Prisma client
cp .env.example .env        # then set passwords (a filled-in .env already exists on this PC)

npm run db                  # terminal 1: starts a local PostgreSQL on port 5433 (leave it running)
npm run db:push             # terminal 2: creates the tables
npm run db:seed             # roles, permissions, chart of accounts, settings, first Super Admin
npm run db:demo             # optional: realistic demo data and one demo user per role
npm run dev                 # http://localhost:3000
```

Log in with `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` from `.env`, then change the password under **My profile**.

### Demo data, kept separate from real records

- `npm run db:demo` creates donors, about 100 donations, 50+ payments, transfers, opening balances and four projects. Every record is flagged `isDemo = true` and is created through the same business services as the app, so all of it is properly posted to the books.
- It also creates demo logins for every role (`manager@`, `accountant@`, `social.worker@`, `inventory.manager@`, `volunteer@` · `demo.dilwin.local`, password `Demo@12345`).
- It **refuses to run** if real (non-demo) accounting entries exist, so demo data can never mix with live books.
- `npm run db:demo:clear` removes every demo record and demo user. **Run it before going live.**

### Useful scripts

| Command | Purpose |
|---|---|
| `npm run db:check` | Accounting integrity check: every entry balances, total Dr = total Cr, documents agree with the ledger, cash is never negative, and so on |
| `npm run typecheck` | TypeScript check |
| `npm run db:studio` | Browse the database in Prisma Studio |
| `npm run build && npm start` | Production build and server |

---

## Architecture

```
prisma/
  schema.prisma        all tables for all phases (users, roles, donors, donations, accounts,
                       journal entries/lines, payments, projects, beneficiaries, cases,
                       inventory, suppliers, volunteers, staff, notifications, audit, documents)
  seed.ts              system data only (no sample records)
  demo.ts              demo data (isDemo) + clear
scripts/
  db.mjs               embedded PostgreSQL for development (uses pg_ctl on Windows)
  check-books.ts       accounting integrity checks
src/
  lib/                 core: auth, permissions (RBAC), accounting engine, money, dates,
                       validation, audit, notifications, uploads, exporters (Excel/PDF)
  server/services/     business logic: donations, payments, accounts (all run in DB transactions)
  server/queries/      read models for the dashboard and list filters
  app/actions/         server actions: validate (zod) → authorise → call service → audit
  app/(erp)/erp/…      ERP pages (server components)
  app/api/…            exports, receipt PDFs, document downloads, donor lookup
  components/          design system (ui/), forms, charts, shell (sidebar/topbar)
```

Every request that changes data follows the same path: **server action → permission check → zod validation → service inside a database transaction → audit log (+ notifications)**. Errors come back as friendly messages and never as stack traces.

## Double-entry accounting

All money flows through `JournalEntry` / `JournalLine`. The posting engine (`src/lib/accounting.ts`):

- rejects entries with fewer than two lines, a line holding both a debit and a credit, negative amounts, **unbalanced totals**, or unknown or inactive accounts;
- never edits or deletes a posted entry. Corrections are **reversal entries** (debits and credits swapped), and the original is kept and marked `REVERSED`;
- links every entry to its source document (receipt or voucher number) for traceability.

| Event | Debit | Credit |
|---|---|---|
| Donation received | Cash / Bank | Donations – *purpose* (income) |
| Pledge recorded | Donations Receivable | Donations – *purpose* |
| Pledge collected | Cash / Bank | Donations Receivable |
| Online donation pending verification | *(not posted until verified)* | |
| Expense approved | Expense category | Accounts Payable |
| Expense paid | Accounts Payable | Cash / Bank |
| Other income received | Cash / Bank | Income category |
| Income expected | Other Receivables | Income category |
| Transfer | To account | From account |
| Opening balance | Asset (or General Fund for liabilities) | General Fund (or the liability) |
| Cancel donation / payment | Reversal of every entry it posted | |

Built-in controls:

- Cash accounts can never go negative.
- A person cannot approve a payment request they created (Super Admin excepted).
- Only non-financial fields can be edited after posting.
- System accounts cannot be deactivated.

Reports: **Credit/Debit register, Cashbook, Bankbook, General Ledger, Journal register, Trial Balance, Income & Expenditure, Balance Sheet, Cash Flow**. Every report supports date filters, Excel, PDF and print.

## Roles

| Role | Access |
|---|---|
| Super Admin | Everything, including users, settings and journal reversals |
| Admin / Manager | Operations, donations, payment approvals, reports (no user or system settings) |
| Accountant | Donations, income, expenses, settlement, journals, cashbook/bankbook, financial reports |
| Social Work Staff | Cases, beneficiaries (including sensitive fields), payment requests |
| Inventory Manager | Stock, purchases, distribution, inventory reports |
| Volunteer | Only their assigned tasks and cases |

Permissions are defined in `src/lib/permissions.ts` and checked on the server for every page, action and API route. Hiding a button is never the only protection.

## Security

- scrypt password hashing; at least 8 characters with letters and numbers.
- Session tokens are random 256-bit values stored hashed; cookies are httpOnly and SameSite=Lax (Secure in production); sessions expire (default 12 h); sessions are revoked on password reset or deactivation.
- Login brute-force throttling (in memory; use Redis if you run several servers).
- zod validation on every input; Prisma parameterised queries (no SQL injection); React output escaping.
- File uploads: type checked from the file contents (PDF/JPG/PNG/WEBP), size limited, stored under random names outside `public/`, and served only after a permission check.
- Security headers (`X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`).
- Secrets live only in `.env` on the server. The Settings page shows whether an integration is *configured*, never its value.
- Audit log of every create, update, approve, cancel, reverse, login and export, with before/after values.

## Credentials you will need later

| Integration | Variables | Where to get them |
|---|---|---|
| PostgreSQL (production) | `DATABASE_URL` | Your host: Neon, Supabase, AWS RDS, DigitalOcean… |
| Razorpay (Phase 5, online donations) | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay Dashboard → Account & Settings → API Keys |
| Razorpay webhook (auto-verification) | `RAZORPAY_WEBHOOK_SECRET` | Razorpay Dashboard → Webhooks → `https://<domain>/api/webhooks/razorpay` |

## Backups

- **Managed PostgreSQL:** turn on automatic daily backups / point-in-time recovery.
- **Self-hosted:** run a daily `pg_dump`, for example `pg_dump "$DATABASE_URL" -Fc -f backups/dilwin-$(date +%F).dump`, keep 30 days, and copy them off the server. Test a restore every quarter (`pg_restore -d <db> file.dump`).
- Back up the `uploads/` folder (invoices and documents) along with the database.

## Deployment checklist

1. Use a hosted PostgreSQL and set `DATABASE_URL`; run `npx prisma migrate deploy` (or `db push` for the first deploy) and `npm run db:seed`.
2. Set `NODE_ENV=production`, strong `SEED_ADMIN_PASSWORD`, `SESSION_TTL_HOURS`.
3. Make sure you did **not** run `db:demo` on production (or run `db:demo:clear`).
4. `npm run build && npm start` behind HTTPS (Nginx/Caddy) or deploy to a Node host. Uploads need persistent disk or object storage.
5. Set up daily backups and test a restore.
