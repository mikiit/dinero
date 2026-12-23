# Dinero

A mobile-first expense tracker you can install on your phone. Track cash, cards and savings in several currencies, set budgets, and share a ledger with your household.

**[Live app](https://dinero-coral.vercel.app)** (free account required) · **[Case study](https://wizflowdev.com/portfolio/dinero/)**

![Dinero home screen on desktop: net worth, recent transactions, monthly summary and accounts](docs/screenshots/home-desktop.webp)

<p align="center">
  <img src="docs/screenshots/home-mobile.webp" width="30%" alt="Home screen on a phone">
  <img src="docs/screenshots/accounts-mobile.webp" width="30%" alt="Accounts screen with a credit card limit and amount owed">
  <img src="docs/screenshots/reports-mobile.webp" width="30%" alt="Monthly spending by category">
</p>

## Features

- **Accounts:** cash, debit, credit and savings. Credit cards show the amount owed, limit, statement day and due day.
- **Transactions:** expenses, income and transfers, with categories, tags, notes and receipt photos. Search and filter the full history.
- **Fast entry:** repeat the last transaction or tap one you enter often.
- **Recurring transactions:** post rent, salary and subscriptions automatically, or confirm each one when it is due.
- **Budgets and reports:** monthly budgets, spending by category and tag, comparison with last month, and 12 months of income and expenses.
- **Shared spaces:** a separate ledger for a household, with invite links and owner, editor and viewer roles.
- **Multiple currencies:** RSD, EUR, USD and AED.
- **Your data:** CSV export and import, plus full account deletion.
- **Installable:** works as a PWA on iOS and Android, with light and dark themes.

## Technical decisions

Silently wrong numbers are the worst bug a finance app can have, so the important rules are enforced in the database as well as in the app.

- **Money is never a float.** Amounts are integers in minor units: `bigint` in Postgres and in application code. All conversion happens in [`lib/money.ts`](lib/money.ts).
- **Balances are calculated, not stored.** A balance is the opening balance plus its transactions. Correcting one adds an adjustment, so the history still adds up.
- **Paying a credit card is a transfer.** The expense was already recorded when the card was used, so it isn't counted twice.
- **Currencies are never mixed.** Totals stay separate per currency. A transfer between currencies stores both the sent and the received amount, so later rate changes don't alter history.
- **Access is controlled by Postgres.** Row Level Security decides who can read and write each personal or shared ledger. Triggers stop a transaction from pointing at another ledger's account or category.
- **Recurring transactions post once.** A unique index on the rule and date prevents duplicates, even if two people open the app at the same moment.
- **No stale balances offline.** The service worker caches static files only. Without a connection you get an offline page, not last week's balance.

## Tech stack

| Area | Tools |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui, Recharts |
| Data | Supabase (Postgres, Auth, Storage), TanStack Query |
| Testing | Vitest |
| Hosting | Vercel |

## Run it locally

You need Node.js 20.9 or newer and a [Supabase](https://supabase.com) project.

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/mikiit/dinero.git
   cd dinero
   npm install
   ```

2. Create `.env.local` with the values from your Supabase project's API settings:

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   ```

3. Apply the database migrations:

   ```bash
   npx supabase login
   npx supabase link --project-ref <your-project-ref>
   npx supabase db push
   ```

4. Start the app at [localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

Email sign-up works with Supabase's default settings. Google sign-in also needs the Google provider enabled in Supabase Auth.

## Tests

```bash
npm run typecheck
npm run lint
npm test
```

Unit tests cover money conversion, currencies, recurring dates, CSV import, reports and access rules. Integration tests run against a real Supabase project and check user isolation, shared-space permissions, balances and database triggers.

The integration tests are skipped unless `SUPABASE_SECRET_KEY` is set in `.env.local`. They create and delete test users, so use a separate development project with anonymous sign-ins enabled.

## Project structure

```text
app/                  Routes, pages and server actions
components/           UI components, grouped by feature
lib/                  Business logic: money, currencies, recurring rules, reports
lib/db/               Typed database access
supabase/migrations/  Schema, RLS policies, triggers and views
```

The original product plan and data model are in [`SPEC.md`](SPEC.md).

## Author

Built by [Miroslav Markovic](https://github.com/mikiit) at [WizFlow](https://wizflowdev.com).
