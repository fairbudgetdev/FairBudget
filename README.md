# FairBudget 💰

<p align="center">
  <img src="public/banner.png" alt="FairBudget Banner" width="100%">
</p>

### Transparent Money Management for Organizations

**FairBudget** is a mobile-first web platform for organization money management, built for small to medium organizations in Indonesia — student organizations (BEM, HIMA, UKM), small NGOs, communities, and small businesses. Every user account is independent and can create or join multiple organizations, and each organization manages its own cash, budgets, and transactions in isolation.

🔍 **Why FairBudget?**

Organization leaders currently manage finances in a fragmented way — a combination of Excel spreadsheets, personal banking apps, and manual calculations. This leads to recording errors, no transparency between committee members, difficulty tracing who recorded or approved an expense, and a heavy administrative burden on the treasurer. FairBudget solves this by providing a single application where organizations can:

- Record income/expenses instantly from a phone, including receipt photos via camera
- Set budgets per department or category with real-time budget vs actual tracking
- Run an expense approval workflow with role-based access control (Admin, Treasurer, Member, Coordinator)
- Generate monthly financial reports with CSV export — all transparent and auditable

## 🚀 Features

- 🔍 **Quick Transaction Logging** – Record income/expenses instantly with number pad, category chips, department selector, and receipt camera.
- 📸 **Receipt Photos** – Direct camera access with auto-compression for expense evidence.
- 📋 **Bulk Transaction Entry** – Log many transactions at once with shared defaults; atomically saved, each follows normal approval rules individually.
- ✅ **Approval Workflow** – Every expense awaits approval (mandatory); small expenses below an org-set threshold are auto-approved. Telegram bot nudges eligible approvers.
- 💰 **Income Receipt Confirmation** – Income recorded by Member enters pending confirmation; cash holders (Admin/Treasurer) confirm actual receipt with optional amount correction.
- 📊 **Budget vs Actual** – Allocate budgets per department and/or category per period; visual progress bars with warning indicators.
- 🗺️ **Department Activity Hub** – Per-department budget tracking, member list, recent activity feed, and recurring templates.
- 👥 **Multi-Organization** – One account belongs to many organizations with a built-in org switcher.
- 🏷️ **Flexible Categories** – Type-agnostic labels that work for both income and expense; seed set with rename, re-icon, or archive.
- 🔐 **Role-Based Access (RBAC)** – Admin (full control), Treasurer (money + approvals), Member (view + own records), plus department Coordinator with scoped approval rights.
- 🔄 **Recurring Transactions** – Monthly fixed templates (AUTO or DRAFT mode); auto-generated on schedule; generated expenses still pass approval.
- 📈 **Financial Charts** – Cash flow trend, expense breakdown by category, budget vs actual — swipeable on mobile, interactive on desktop.
- 📑 **Tiered Reports & CSV Export** – Weekly (live), Monthly (closed months served from snapshots), Yearly (aggregated from monthly snapshots), Custom Range (live). Filterable by department and category.
- 🔒 **Month-End Close & Reconciliation** – Guided Tutup Buku flow: compare app balance against real cash, resolve mismatches (missed entries or audited adjustment), lock the period with a report snapshot.
- 🔎 **History, Search & Filter** – Paginated transaction list with text search, filters (type, category, department, approval status, date range). Default window = last 7 days (WIB).
- 🧾 **Audit Trail** – Every transaction records creator, approver, and timestamps; every edit is logged (actor, before→after); locked-period corrections via reversing entry.
- 📱 **Mobile-First UI** – All screens from 320px width, 44px touch targets, bottom tab bar, primary actions in thumb zone.
- 🌐 **Telegram Integration** – Approvers get Telegram bot nudges with deep-link to approval page; one-time account linking via `t.me/<bot>?start=<token>`.
- 👤 **Account Management (Akun tab)** – Profile edit, change password / Google sign-in indicator, Telegram linking, org list with switch/create/join, and logout — kept separate from org settings.

## 🤝 Team

| Full Name            | Nick   | Telegram    | GitHub                                | Role       |
| -------------------- | ------ | ----------- | ------------------------------------- | ---------- |
| Raditya Abiansyah    | Radit  | @radityaabi | [view](https://github.com/radityaabi) | Full Stack |
| Rudi Heriansyah      | Rudi   | @rudihedev  | [view](https://github.com/rudihedev)  | Backend    |
| Ahmad Danesh Sudiono | Danesh | @ADaneshS1  | [view](https://github.com/ADaneshS1)  | Frontend   |

## 🔗 Links

- FairBudget Web: <https://fairbudget.app>
- FairBudget API: <https://api.fairbuget.app>

Repositories:

- Frontend Web: <https://github.com/fairbudgetdev/fairbudget-web>
- Backend API: <https://github.com/fairbudgetdev/fairbudget-api>

## 🔎 Inspirations

- [Splitwise](https://splitwise.com)
- [Money-Budget & Expense Tracker](https://play.google.com/store/apps/details?id=com.finanstakip.app&hl=id)
- [Money Lover](https://moneylover.me)
- [Money Tracker](https://moneytracker.id/)

## ERD

_(ERD diagram will be added)_

## Flowchart

```mermaid
flowchart TD
    A[User Opens App] --> B{Registered?}
    B -->|No| C[Register / Masuk dengan Google]
    B -->|Yes| D[Select or Create Organization]
    D --> E[Dashboard - View Summary]
    E --> F[Record Transaction via FAB +]
    F --> G[Choose: Photo / Manual / Bulk]
    G --> H[Fill Amount, Category, Department, Note]
    H --> I[Submit Transaction]
    I --> J{Approval Check}
    J -->|Income by Admin/Treasurer| K[Auto-APPROVED - Balance Updated]
    J -->|Income by Member| L[PENDING - Menunggu Konfirmasi Dana]
    J -->|Expense below threshold| M[Auto-APPROVED]
    J -->|Expense >= threshold| N[PENDING - Needs Approval]
    L --> O[Admin/Treasurer confirms receipt]
    N --> P[Approver receives Telegram nudge / in-app badge]
    P --> Q[Lihat & Setujui - Approve or Reject]
    O --> K
    Q -->|Approve| K
    Q -->|Reject| R[REJECTED - Reason shown to creator]
    E --> S[Month-End: Tutup Buku]
    S --> T[Compare app balance vs real cash]
    T -->|Match| U[Lock Period - Snapshot Saved]
    T -->|Mismatch| V[Resolve: missed entries or Penyesuaian Kas]
    V --> U
```

## Getting Started

### Prerequisites

- [Bun](https://bun.sh) (runtime + package manager)
- PostgreSQL (local or remote)

### Installation

Clone the repo:

```sh
git clone https://github.com/fairbudgetdev/fairbudget.git
cd fairbudget
```

Copy and edit `.env` file:

```sh
cp .env.example .env
```

Install the dependencies:

```bash
bun install
```

### Development

Start the development server with HMR:

```bash
bun run dev
```

Your application will be available at `http://localhost:5173`.

## Building for Production

Create a production build:

```bash
bun run build
```

## Tech Stack

**Frontend:** React 19 + Vite + TypeScript · Tailwind CSS v4 + shadcn/ui · TanStack Query v5 · Recharts · React Hook Form + Zod

**Backend:** Bun + Hono v4 · TypeScript · Prisma + PostgreSQL · Better Auth (email/password + Google OAuth) · Zod · Telegram Bot API · Resend · Vercel Blob · Pino + Axiom · Sentry · Railway + Docker

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
