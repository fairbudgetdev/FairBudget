# PRD — Project Requirements Document

## 1. **Overview**

FairBudget is a mobile-first web platform for organization money management, designed for small to medium organizations in Indonesia — student organizations (BEM, HIMA, UKM), small NGOs, communities, and small businesses. Every user account is independent and can create or join multiple organizations, and each organization manages its own cash, budgets, and transactions in isolation.

**Problem being solved:**
Organization leaders currently manage finances in a fragmented way — a combination of Excel spreadsheets, personal banking apps, and manual calculations. This leads to recording errors, no transparency between committee members, difficulty tracing who recorded or approved an expense, and a heavy administrative burden on the treasurer (e.g., forgetting to log a purchase after paying at a store).

**Main Goal:**
Provide a single application where organizations can record income/expenses instantly from a phone (including receipt photos via camera), set budgets per department or category, run an expense approval workflow with role-based access control (Admin, Treasurer, Member), and generate monthly financial reports with CSV export — all transparent and auditable.

## 2. **Requirements**

- **Authentication:** Register/login with email + password **or Google account (OAuth)** — one-tap sign-in for Gmail users; password reset via emailed link applies to password accounts only.
- **Account Management:** A dedicated **👤 Akun tab** in the bottom navigation (5th tab, visible to every role) — edit profile (name, photo), security (change password for password accounts; Google accounts show a "Masuk via Google" indicator instead), "Hubungkan Telegram" (link/unlink the account for approval nudges), "Organisasi Saya" (list of joined orgs with roles, switch active org, create or join another), and logout. Kept **separate from the Pengaturan tab** so users never confuse "my profile" with "organization settings"; account content is org-independent — identical regardless of the active organization.
- **Multi-Organization:** One user account is org-independent and can belong to many organizations at once (with an org switcher).
- **Role-Based Access (RBAC):** Three roles per organization — **Admin** (full control), **Treasurer** (money management + approvals), **Member** (view + record own transactions). Additionally, each department can have one **Coordinator (department lead)** — a Member of that department appointed by Admin, who gains **department-scoped approval rights**: they can approve/reject expenses tagged to their own department (org-level Admin/Treasurer can still approve anything). **Coordinator** is a department attribute, not a fourth global role; income receipt confirmation stays with Admin/Treasurer since only cash holders can confirm money arrived.
- **Optional Departments:** An organization may create departments (e.g., Acara, Humas, Danus) each with its own budget, or run entirely without departments (budget by category only).
- **Flexible Categories:** Categories are type-agnostic labels (the same category works for both income and expense); the system seeds a starter set that each organization can add to, rename, re-icon, or archive.
- **Money as Integer Rupiah:** All monetary values are stored as whole-Rupiah integers (no decimals) so ledger math stays exact.
- **Approval Workflow (mandatory):** Approval is a built-in organization-level control and cannot be disabled. The unifying rule: **any transaction recorded by someone who doesn't hold the cash must be confirmed by a cash holder (Admin/Treasurer) before it touches the balance.**
  - **Expense:** created as `PENDING`, requires approval. Eligible approvers: org-level **Admin/Treasurer** for any expense, plus the department's **Coordinator** for expenses tagged to their department — so department spending doesn't bottleneck on the org treasurer. The org may set a threshold to auto-approve small expenses below it (default `0` = every expense is reviewed). The creator cannot approve their own expense when ≥ 2 eligible approvers exist; a solo-treasurer org may self-approve so work is never blocked.
  - **Income:** approval means **receipt confirmation** ("has the money actually arrived?"), not permission — so the threshold does not apply. Income recorded by an Admin/Treasurer is auto-`APPROVED` (they hold the cash; they record it because it arrived). Income recorded by a **Member** is created as `PENDING` — "Menunggu Konfirmasi Dana Diterima" — and only counts toward the balance after an Admin/Treasurer confirms it; the confirmer may **correct the amount** to what was actually received (audit-logged, before → after).
- **Telegram Approval Nudges:** Approvers are notified of pending items via a **Telegram bot message** carrying a [Lihat & Setujui] deep link to the approval page; the in-app badge is the always-on fallback, so Telegram accelerates approvals but never gates them. Users link their Telegram **once per account** (optional, skippable) — from an onboarding step or the Akun tab — via a `t.me/<bot>?start=<token>` deep link; anyone holding an approver role (Admin/Treasurer/Coordinator) who hasn't linked sees a persistent reminder banner. Email is not used for nudges — Resend serves password reset only.
- **Audit Trail:** Every transaction records creator, approver, and timestamps; every edit is logged (actor, before → after); transactions in locked/closed periods are corrected via a reversing entry, never edited in place.
- **Recurring Transactions:** Monthly fixed income/expenses (rent, salaries/honorarium, dues, internet) are defined once as templates and generated automatically on schedule — **AUTO mode** (fixed amount, posted directly) or **DRAFT mode** (variable amount, treasurer confirms and adjusts). Generated expenses still pass through the approval workflow.
- **Month-End Close & Reconciliation:** Each month the treasurer closes the books through a guided flow: the app's balance is compared against real cash/bank; any gap must be resolved by adding missed transactions or posting an audited adjustment entry ("Penyesuaian Kas", reason required). Closing **locks the period** (corrections only via reversing entry) and stores a report snapshot — locked months are served from the snapshot, never recomputed.
- **Link-First Member Invitation:** Members join via links shared over WhatsApp/Telegram/etc (reusable link → auto-join as Member, or targeted invite with a pre-assigned role); onboarding never depends on email delivery.
- **Bulk Transaction Entry:** Record many transactions in one screen (e.g., a stack of receipts after an event, or missed entries found during reconciliation) — shared defaults (date, department) applied to all rows, per-row amount/category/note/photo, saved atomically in one action; each row then follows the normal approval/confirmation rules individually.
- **History, Search & Filter:** Chronological transaction list with text search and filters (type, category, **department**, approval status, date range — free date-to-date via calendar picker). **Default window = last 7 days (WIB)** so the list never loads the full history up front; widening the range is an explicit user action. Results are paginated (infinite scroll, ~20 per page). All filters are **query parameters on the single transactions endpoint** (e.g., `?departmentId=…&from=…&to=…`) — no separate per-department endpoints; the backend always queries a bounded, indexed date range.
- **Tiered Reports & Export:** Four reporting views — **Weekly** (Mon–Sun WIB, live operational view, no locking), **Monthly** (the accounting unit: income statement, budget vs actual; closed months served from their snapshot, the open month computed live), **Yearly** (aggregation of the 12 monthly snapshots plus the live open month — never recomputed from raw transactions), and **Custom Range (date-to-date)** — any start/end date (e.g., an event spanning 28 Jun–3 Jul), always computed live from indexed transaction queries; snapshots only optimize the standard month views. All reports are **filterable by department and category** (e.g., a monthly report scoped to "Acara" only) — closed months keep filtering from the snapshot's per-category/department breakdown. CSV export available on every view and respects the active period + filters; opens in Excel/Google Sheets.
- **Financial Charts:** Visual charts for financial data — monthly cash flow trend, expense breakdown by category, and budget vs actual comparison; simplified and swipeable on mobile, fully interactive on tablet/desktop.
- **Mobile-First UI:** All screens designed from 320px width up, minimum 44px touch targets, primary actions in the thumb zone, bottom tab bar; performance budget of < 200KB initial bundle and < 3s time-to-interactive on 3G.
- **Timezone Consistency:** All period calculations (monthly rollups, "today") use **Asia/Jakarta (WIB)** regardless of device timezone.

## 3. **Core Features**

- **Organization Finance Dashboard:** Summary of total cash, income/expense flow, department budget status (progress bars), and a list of transactions awaiting approval — all on one home screen.
- **Quick Transaction Logging + Receipt Photos:** A phone-optimized entry form: Income/Expense toggle, number pad, category chips, optional department, and direct camera access for receipt upload with auto-compression.
- **Bulk Transaction Entry (Tambah Banyak):** A multi-row entry screen for logging several transactions at once — set shared defaults (date, department, type) once, then fill compact rows (amount, category, note, optional photo); duplicate a row for similar items, remove with swipe. One "Simpan Semua" posts everything atomically (all saved or none); each transaction then enters the approval/confirmation flow on its own merits (thresholds apply per item, not to the total).
- **Expense Approval Workflow (mandatory):** Every expense awaits approval by default (small expenses below the org's optional threshold are auto-approved); approvers get a Telegram nudge (Bot API — for accounts that have linked Telegram) plus an in-app badge, then approve/reject from a detail screen (including swipe actions in the list).
- **Income Receipt Confirmation:** Income recorded by a Member enters as "Menunggu Konfirmasi Dana Diterima" and only moves the balance after an Admin/Treasurer confirms the money actually arrived — with the option to correct the amount to what was received (audit-logged). Income recorded by Admin/Treasurer posts immediately. UI labels differ from expense approval: **"Konfirmasi Diterima" / "Belum Diterima"** instead of Setujui/Tolak.
- **Budget vs Actual:** Budget allocation per department and/or category per period (monthly or per-event), with warning indicators when spending exceeds the budget.
- **Tiered Financial Reports & CSV Export:** One Laporan screen with a period switcher — **Mingguan | Bulanan | Tahunan | Kustom**. Weekly: live Mon–Sun view for operational monitoring. Monthly: income statement, budget vs actual, category breakdown; closed months show a `🔒 Ditutup` badge and are served from the snapshot, the running month shows `⏳ Berjalan` and is computed live. Yearly: 12 month-bars plus annual totals, assembled from monthly snapshots. Kustom: free date-to-date range via calendar picker (e.g., 28 Jun–3 Jul for a multi-day event), computed live. **Report filters:** chips for department and category scope the whole screen — summary, charts, and budget-vs-actual all recalc to the selected scope (from the snapshot for closed months, live otherwise); active period + filters carry into the CSV export. CSV export of transactions and summaries on every view.
- **Financial Charts & Visualization:** Charts on the dashboard and reports screens — cash flow trend (income vs expense per month, bar/line chart), expense breakdown by category (donut chart), and budget vs actual per department (horizontal bars). On mobile they render as simplified swipeable cards; on tablet/desktop as full interactive charts with tooltips.
- **Department Activity Hub:** Every department has its own detail page — budget vs actual for the running period, income/expense totals, its member list, its recurring templates, and a recent-activity feed (transactions awaiting approval + latest approved, budget changes).
- **Organization & Member Management:** Create an organization (creator becomes Admin), invite members via WhatsApp link or targeted role invite, change member roles/departments, and remove members (their ledger records are retained for audit).
- **Account Management (Akun tab):** A standalone **👤 Akun** tab — profile edit, change password / Google sign-in indicator, "Hubungkan Telegram" row (link/unlink for approval nudges via bot deep link), "Organisasi Saya" org list with switch/create/join, and logout. The **Pengaturan tab stays purely organizational** (org profile, members, departments, categories, threshold, recurring; read-only for MEMBER) — the two are never mixed, so a page is always clearly "my account" or "this organization".
- **Audited Corrections:** Everyday transaction edits are written to an audit log (who, when, before → after); transactions in locked periods are corrected via void/reversing entry so already-reported figures never change.
- **Recurring Transactions:** Define monthly templates (e.g., "Sewa Sekretariat Rp 1.000.000 every 1st") that auto-generate transactions — fixed amounts post automatically (AUTO), variable ones appear as drafts to confirm and adjust (DRAFT). Cuts the most commonly forgotten entries; expenses still go through approval.
- **Month-End Close & Reconciliation:** A guided "Tutup Buku" flow — the app shows its computed balance, the treasurer confirms it matches physical cash + bank; mismatches are resolved (find missing entries or post an audited "Penyesuaian Kas" adjustment) before the month locks and its report snapshot is saved.

## 4. **User Flow**

**a. Treasurer Flow — Record an Expense:**

1. Open the "Keuangan" tab → tap the "+" FAB.
2. A bottom sheet appears: choose "Ambil Foto Struk" (take receipt photo), "Isi Manual" (manual entry), or "Tambah Banyak" (bulk entry — see flow f).
3. Fill the form: [Masuk | Keluar] toggle, amount (number pad), category (chips), department (optional), note.
4. Optional: capture a receipt photo via camera → auto-compressed → attached.
5. Submit → an expense is created as _Pending Approval_ (auto-approved only if below the org's threshold). Income posts immediately when recorded by Admin/Treasurer; income recorded by a Member enters as _Menunggu Konfirmasi Dana Diterima_ until a cash holder confirms it.
6. Success toast appears and the dashboard updates.

**b. Approver Flow — Approve an Expense (Admin/Treasurer, or the department's Coordinator for its own expenses):**

1. Receives a Telegram message from the FairBudget bot — "Rizky logged expense Rp 500K — needs approval" (sent to every eligible approver who has linked Telegram, excluding the creator) — or sees the in-app notification badge.
2. Taps the [Lihat & Setujui] button in the message → deep link to the approval page (login first if needed, with return-to).
3. Reviews the expense details along with the receipt photo.
4. Chooses [✓ Setuju] (approve) or [✕ Tolak] (reject, with a reason note).
5. Approved → counts toward the balance and budget vs actual; rejected → returned to the creator and never affects the balance.
6. **Income variant:** a Member-recorded income shows **"Konfirmasi Diterima" / "Belum Diterima"** instead of Setujui/Tolak. Before confirming, the Admin/Treasurer may correct the amount to what was actually received (e.g., recorded Rp 1.000.000, received Rp 900.000) — the correction is audit-logged; only the confirmed amount moves the balance.

**c. Organization Onboarding Flow (Admin):**

1. Register an account (email + password, or one-tap **"Masuk dengan Google"**) → optional onboarding step **"Hubungkan Telegram"** (opens the bot deep link; skippable — can always be done later from the Akun tab) → empty state: [Buat Organisasi] or [Punya link undangan?].
2. Create an organization (name + type) → creator automatically becomes **Admin** → lands on the Dashboard.
3. (Initial setup): create departments (optional), tailor categories, set the approval threshold and opening balance.
4. Open Settings → Members → "Link Undangan" → share it to the organization's WhatsApp group.
5. Members tap `/join/{orgToken}` → register/login → auto-join as **Member**.
6. For specific roles (e.g., Treasurer): send a targeted invite `/invite/{token}` with a pre-assigned role, or change the member's role from the Members screen.
7. Anyone holding an approver role (Admin/Treasurer/Coordinator) who hasn't linked Telegram sees a persistent dashboard banner — "Hubungkan Telegram agar menerima notifikasi persetujuan" — until they link (one tap on the bot deep link).

**d. Month-End Close Flow — Tutup Buku (Treasurer/Admin):**

1. Start of a new month → dashboard shows a reminder: "Tutup Buku Juni?".
2. Open the close screen → app shows the computed balance: "Total Kas menurut aplikasi: Rp 15.200.000" plus any still-pending approvals (must be resolved first).
3. Treasurer verifies against reality (physical cash + bank balance).
4. **Match** → tap [Tutup Buku] → period `2026-06` locks, the monthly report snapshot is saved, and reports for that month are served from the snapshot.
5. **Mismatch** → enter the real balance → app shows the difference → resolve it: add the missed transactions (backdated into the open month), or post an adjustment entry (category "Penyesuaian Kas", reason note required, fully audited) → then close.
6. After locking: corrections to that month only via void/reversing entry; missed entries discovered later are recorded in the current month with a note of the original date.

**e. Budget Allocation Flow — Atur Anggaran (Admin/Treasurer):**

> Allocating a budget is a **plan (pagu), not a cash transfer** — the organization's cash stays in one pool; an allocation only sets the ceiling that approved expenses are compared against (budget vs actual). Nothing moves between departments.

1. Open Pengaturan → Departemen (or tap a budget card on Beranda) → select a department — or, for orgs without departments, open "Anggaran per Kategori".
2. Tap "Atur Anggaran" → choose the period: a month (e.g., Juli 2026) or a named event (e.g., "event:makrab").
3. Enter the allocation amount (e.g., Acara · Juli 2026 · Rp 5.000.000). Optionally break it down further per category within the department (e.g., Konsumsi Rp 2.000.000, Perlengkapan Rp 1.000.000).
4. Shortcut "Salin dari bulan lalu" copies last month's allocations as a starting point.
5. Save → upsert on the unique key (org, department, category, period) — re-saving the same scope+period updates the amount instead of duplicating.
6. From that moment the dashboard and Laporan track approved expenses against the allocation: progress bar turns amber at ≥ 80%, red when over. Over-budget **flags, never blocks** — recording reality always wins; the flag is the signal to Admin to re-plan.
7. Changing an allocation mid-period is allowed (Admin/Treasurer) and is audit-logged (who, before → after); allocations in closed months are locked like everything else.

**f. Bulk Entry Flow — Tambah Banyak (Treasurer/Admin/Member):**

1. FAB "+" → bottom sheet → "Tambah Banyak".
2. Set shared defaults at the top: date (e.g., yesterday's event), department (e.g., Acara), type ([Masuk | Keluar]) — every new row inherits them; any row can override.
3. Fill compact rows: amount + category chip + short note + optional receipt photo. "＋ Tambah Baris" adds a row; "Duplikat" copies a similar one (e.g., three parking receipts); swipe left deletes.
4. Running footer shows "8 transaksi · Total Rp 2.350.000".
5. Tap "Simpan Semua" → all rows are validated and posted **atomically** (one fails = nothing saved, the failing row is highlighted).
6. Each saved transaction then follows the normal rules individually: expenses ≥ threshold → `PENDING`, Member-recorded income → "Menunggu Konfirmasi Dana Diterima". Approvers see them as separate items (can approve one, reject another).

**Key screens (illustrative) — Tiered Reports & Month-End Close:**

_Laporan tab with period switcher (monthly view, closed month):_

```
┌───────────────────────────────────────┐
│  Laporan                       [⬇]    │
│  [Mingguan][●Bulanan][Tahunan][Kustom]│
│                                       │
│  ◀   Juni 2026   ▶      🔒 Ditutup    │
│  [Departemen ▾] [Kategori ▾]          │
├───────────────────────────────────────┤
│  Masuk    Rp 3.500.000          🟢    │
│  Keluar   Rp 2.100.000          🔴    │
│  Surplus  +Rp 1.400.000               │
│                                       │
│  Tren 6 Bulan     ▂ ▄ ▆ ▃ ▅ █         │
│  Per Kategori          (donut)        │
│  🍔 Konsumsi     Rp 800K   38%        │
│  Budget vs Realisasi                  │
│  Acara  ████████░░  80%               │
│                                       │
│  [⬇ Ekspor CSV]                       │
└───────────────────────────────────────┘
```

_Month-end reminder (dashboard, start of a new month):_

```
┌──────────────────────────────────────┐
│ ⚠️  Juni 2026 belum ditutup          │
│     Rekonsiliasi & kunci laporan     │
│              [Tutup Buku Sekarang →] │
└──────────────────────────────────────┘
```

_Close screen — pre-check + reconciliation:_

```
┌──────────────────────────────────────┐
│  ← Tutup Buku — Juni 2026            │
├──────────────────────────────────────┤
│  Pra-syarat                          │
│  ✓ 47 transaksi tercatat             │
│  ⚠ 2 pengajuan masih PENDING         │
│    → [Selesaikan dulu]               │
│                                      │
│  Total Kas menurut aplikasi          │
│         Rp 15.200.000                │
│                                      │
│  Cocok dengan kas fisik + saldo      │
│  rekening organisasi?                │
│                                      │
│  [✓ Cocok — Tutup Buku]              │
│  [✕ Tidak Cocok]                     │
└──────────────────────────────────────┘
```

_Mismatch resolution:_

```
┌──────────────────────────────────────┐
│  ← Selisih Kas — Juni 2026           │
├──────────────────────────────────────┤
│  Saldo aplikasi   Rp 15.200.000      │
│  Saldo nyata      [Rp 14.950.000]    │
│  ──────────────────────────────      │
│  Selisih          -Rp 250.000   🔴   │
│                                      │
│  Penyelesaian:                       │
│  ( ) Catat transaksi yang terlewat   │
│  (●) Buat Penyesuaian Kas            │
│      Alasan (wajib):                 │
│      [Struk parkir hilang, estimasi] │
│                                      │
│  [Posting & Tutup Buku]              │
└──────────────────────────────────────┘
```

_After closing (report header):_

```
│  ◀   Juni 2026   ▶      🔒 Ditutup   │
│  Ditutup oleh Rizky · 1 Jul 2026     │
│  Penyesuaian: -Rp 250.000 (1 entri)  │
```

> Unclosed months escalate the reminder ("Mei & Juni belum ditutup") but never block transaction logging — closing is encouraged, not forced.

## 5. **Architecture**

The system is split into **two separate repositories**: a **frontend repo** (React 19 SPA built with Vite, deployed as static assets) and a **backend repo** (a deliberate monolith API on **Bun + Hono**, right-sized for the scale — no microservices or queues). The two communicate exclusively over HTTPS REST with Bearer JWT; the **OpenAPI 3.1 spec** (auto-generated from Hono routes via `@hono/zod-openapi`) serves as the contract between the repos.

Authentication uses Better Auth (JWT access + refresh tokens) with an RBAC middleware on every request. Data lives in a single PostgreSQL database via Prisma; per-organization data isolation is enforced through the `organizationId` foreign key. Receipt images are stored in Vercel Blob, approval nudges go out through the **Telegram Bot API** (fire-and-forget `sendMessage` with a [Lihat & Setujui] deep-link button; Resend remains for password-reset email only), and client data sync uses TanStack Query (polling + refetch-on-focus — no WebSockets). Observability: Sentry (errors) + Pino → Axiom (structured logs). The backend (API + PostgreSQL) is hosted on Railway with Docker; the frontend SPA is deployed separately as static assets.

Telegram linking is one-time per user account: the app opens `t.me/<bot>?start=<token>` (a short-lived signed token — no extra table needed); when the user taps **Start**, Telegram calls the API's `POST /webhooks/telegram` endpoint (verified via `X-Telegram-Bot-Api-Secret-Token`), which resolves the token and stores the chat ID in `Users.telegram_chat_id`. Nudges fan out to every eligible approver (Admin/Treasurer, plus the department's Coordinator, minus the creator) whose account is linked; unlinked approvers still get the in-app badge, so Telegram is an accelerator, never a gate. First approver to act wins — the API guards the `PENDING → APPROVED/REJECTED` transition so a second tap just shows the already-decided state.

Two additions to the otherwise request-driven monolith: a **daily cron job** (Railway cron) that generates transactions from recurring templates whose `next_run_date` is due, and **report snapshots** — when a month is closed (reconciliation flow), its summary is persisted in `monthly_closings` and served as-is, so reporting never recomputes locked periods; only the current open month is aggregated live (backed by composite indexes on `(organization_id, approval_status, date)`).

### Derived Values — Calculation Formulas (no stored balances)

Balances are deliberately **not stored** on `Organizations` or `Departments` — transactions are the single source of truth, and a cached balance column would be a second source of truth that drifts (every approve/reject/void/amount-correction path would have to update it atomically, with row locking against concurrent approvers). Instead, every read below is **bounded**: one snapshot lookup plus an aggregate over the open period only — no query ever scans full transaction history. Shared rules: only `approval_status = APPROVED` rows count (`PENDING`/`REJECTED` never touch any figure); all period boundaries use WIB; all aggregates hit the composite index `(organization_id, approval_status, date)`.

**1. Total Kas (organization balance) — snapshot chain + open delta:**

```
last_close = MonthlyClosings WHERE organization_id = :org
             ORDER BY period DESC LIMIT 1          -- 1 indexed row; may be none
base       = last_close.app_balance                -- or Organizations.opening_balance
                                                   --   if the org has never closed a month
delta      = SUM(amount WHERE type = INCOME) − SUM(amount WHERE type = EXPENSE)
             FROM Transactions
             WHERE organization_id = :org
               AND approval_status = APPROVED
               AND date ≥ first day after last_close.period    -- open months only

Total Kas  = base + delta
```

The delta window covers only the months after the last close (typically one; a few if the treasurer is behind on Tutup Buku — the dashboard reminder keeps this short). Backdating is only allowed into open months, so closed snapshots stay valid by construction.

**2. Dashboard "bulan ini" stats (Masuk / Keluar):**

```
masuk  = SUM(amount) WHERE org AND APPROVED AND type = INCOME  AND date IN current month (WIB)
keluar = SUM(amount) WHERE org AND APPROVED AND type = EXPENSE AND date IN current month (WIB)
```

**3. Budget vs Actual (per department and/or category, per period):**

```
actual = SUM(amount) WHERE org AND APPROVED AND type = EXPENSE
           AND department_id / category_id matches the Budget row's scope
           AND date IN Budgets.period
         -- open month: computed live; closed month: read from the snapshot's
         --   per-department/per-category breakdown in MonthlyClosings.summary
ratio  = actual / Budgets.amount      -- ≥ 80% amber, > 100% terracotta (flag, never block)
```

**4. Reports by tier:**

```
Bulanan (closed)  : served verbatim from MonthlyClosings.summary — never recomputed
Bulanan (open)    : live aggregate over the month, GROUP BY category / department
Tahunan           : Σ of the 12 monthly snapshots + live open month — never a raw full-year scan
Mingguan / Kustom : always live — bounded date-range aggregate over the composite index
```

**5. Department hub totals:** formulas 2 and 3 with an extra `department_id = :dept` filter. Departments have **no balance of their own** — an allocation is a pagu (plan), not a cash transfer; the organization's cash is one pool — so a department only has spent-vs-budget and per-period totals, never a saldo.

**6. Tutup Buku (month-end close):**

```
app_balance = base (previous close) + delta (open months up to & incl. the closing month)
selisih     = actual_balance (entered by treasurer) − app_balance
```

On close, `app_balance` and the report `summary` are computed once and written to `MonthlyClosings` **in the same DB transaction** that locks the period — so the snapshot is guaranteed equal to the live computation at close time.

If aggregate reads ever become a real bottleneck (thousands of orgs × high traffic), the escalation path is an API-layer cache per organization (invalidated on approved mutations) — never a stored balance column.

```mermaid
sequenceDiagram
    actor Treasurer
    participant SPA as Frontend Repo — React SPA (static hosting)
    participant API as Backend Repo — Bun + Hono API (Railway)
    participant DB as PostgreSQL
    participant Blob as Vercel Blob
    actor Approver as Admin/Approver

    Treasurer->>SPA: Open "+" form → fill expense + receipt photo
    SPA->>API: POST /orgs/{slug}/transactions (Bearer JWT)
    API->>API: Auth + RBAC + Zod validation
    API->>Blob: Upload receipt (compressed)
    Blob-->>API: Receipt URL
    API->>DB: Save transaction (status: PENDING if ≥ threshold)
    DB-->>API: OK
    API-->>SPA: Return transaction
    SPA-->>Treasurer: Success toast, dashboard updated

    API->>Approver: Telegram nudge (Bot API sendMessage, deep-link button) + in-app badge

    Approver->>SPA: Tap [Lihat & Setujui] → approval page
    SPA->>API: GET transaction detail + receipt
    API->>DB: Query transaction
    DB-->>API: Transaction data
    API-->>SPA: Show details + receipt photo

    Approver->>SPA: Tap "Setuju" (approve)
    SPA->>API: POST /transactions/{id}/approve
    API->>API: Check approver ≠ creator (if ≥2 approvers)
    API->>DB: Update status = APPROVED (+ approvedBy, approvedAt)
    DB-->>API: OK
    API-->>SPA: Balance & budget vs actual updated
```

## 6. **Database Schema**

The application uses a relational database (PostgreSQL). Data is separated per organization through the `organizationId` relation; users connect to organizations through the `ORG_MEMBERS` join table, which carries the role. All money columns are **Integer (whole Rupiah)**.

> **Conventions:** every table carries `created_at` / `updated_at` timestamps (listed explicitly below); `AuditLogs` is append-only so it carries `created_at` only. Auth/session tables and the OAuth account-link table (Google sign-in) are **managed by Better Auth** and omitted here.

**Tables and Columns:**

1. **`Users` — User Accounts (org-independent)**
   - `id` (UUID): Primary Key.
   - `name` (String): Display name (e.g., "Rizky Pratama").
   - `email` (String): Login email, unique (e.g., `rizky@gmail.com`).
   - `password_hash` (String, nullable): Argon2id-encrypted password; `null` for Google-OAuth accounts.
   - `image` (String, nullable): Profile photo URL (Akun tab avatar).
   - `email_verified` (DateTime, nullable): When the email was verified; `null` = not yet (Google accounts arrive pre-verified).
   - `telegram_chat_id` (String, nullable, unique): Telegram chat ID captured when the user links their account via the bot deep link (`/start <token>` → webhook); `null` = not linked — approval nudges fall back to the in-app badge only. Org-independent: one link serves every organization the user belongs to.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.

2. **`Organizations` — Organization Entities**
   - `id` (UUID): Primary Key.
   - `name` (String): Organization name (e.g., "BEM Fakultas Teknik").
   - `slug` (String): Unique URL identifier (e.g., `bem-ft` → `/orgs/bem-ft`).
   - `type` (String): Organization kind (e.g., "student-org", "ngo", "business").
   - `opening_balance` (Integer): Starting cash before the first logged transaction — base of Total Kas.
   - `approval_threshold` (Integer): Expenses below this are auto-approved; default `0` = every expense reviewed (e.g., `500000`).
   - `created_by_id` (UUID): FK to _Users_ — creator, becomes first Admin.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.

3. **`OrgMembers` — User ↔ Organization Join Table + Role**
   - `id` (UUID): Primary Key.
   - `user_id` (UUID): FK to _Users_.
   - `organization_id` (UUID): FK to _Organizations_.
   - `role` (Enum): `ADMIN`, `TREASURER`, or `MEMBER` — per org (same user can differ across orgs).
   - `department_id` (UUID, nullable): FK to _Departments_ (e.g., member of "Humas"); `null` = unassigned.
   - `created_at` (DateTime): Row creation timestamp — doubles as the join date.
   - `updated_at` (DateTime): Last-update timestamp.
   - Unique per (`user_id`, `organization_id`) — no double join.

4. **`Departments` — Divisions within an Organization (Optional)**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_.
   - `name` (String): Department name (e.g., "Acara", "Humas", "Danus").
   - `approval_threshold` (Integer, nullable): Overrides org threshold when set (e.g., `2000000` for "Acara").
   - `lead_member_id` (UUID, nullable): FK to _OrgMembers_ — the department's **Coordinator**, appointed by Admin from the department's members; gains approval rights for this department's expenses. `null` = no lead, approvals go to Admin/Treasurer only.
   - `archived_at` (DateTime, nullable): Soft-delete — hidden from pickers, old transactions stay valid.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.

5. **`ChartOfAccounts` — Transaction Category Labels**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_ — categories are per-org.
   - `name` (String): Category label, unique per org (e.g., "Konsumsi"); usable on both income and expense.
   - `icon` (String, nullable): Emoji chip icon (e.g., `🍔`).
   - `archived_at` (DateTime, nullable): Soft-delete.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.

6. **`Transactions` — Income/Expense Ledger**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_.
   - `category_id` (UUID): FK to _ChartOfAccounts_, required.
   - `amount` (Integer): Whole Rupiah, always positive (e.g., `500000`); direction comes from `type`.
   - `type` (Enum): `INCOME` (Masuk) or `EXPENSE` (Keluar).
   - `approval_status` (Enum): `PENDING` (not in balance) / `APPROVED` (counted) / `REJECTED` (never counted). Expense: pending unless below threshold. Income: auto-`APPROVED` when recorded by Admin/Treasurer; `PENDING` (receipt confirmation) when recorded by a Member.
   - `receipt_url` (String, nullable): Receipt photo URL (Vercel Blob).
   - `date` (DateTime): When the transaction happened (user-chosen, can differ from creation time).
   - `created_by_id` (UUID): FK to _Users_ — recorder (audit).
   - `approved_by_id` (UUID, nullable): FK to _Users_ — approver/confirmer; `null` while pending.
   - `approved_at` (DateTime, nullable): When it was approved/rejected/confirmed.
   - `rejection_reason` (String, nullable): Required note when rejected or income marked "Belum Diterima"; shown to the creator.
   - `department_id` (UUID, nullable): FK to _Departments_ (e.g., "Acara"); `null` = org-level.
   - `reversal_of_id` (UUID, nullable, unique): Self-reference — reversing entry that voids a locked-period transaction; unique = reversed once only.
   - `recurring_id` (UUID, nullable): FK to _RecurringTransactions_ — set when generated from a template; `null` = manual entry.
   - `created_at` (DateTime): Row creation timestamp (when it was logged — can differ from `date`).
   - `updated_at` (DateTime): Last-update timestamp.

7. **`Budgets` — Budget Allocations per Period**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_.
   - `department_id` (UUID, nullable): Scope to one department; `null` = org-wide.
   - `category_id` (UUID, nullable): Scope to one category; combinable with department.
   - `amount` (Integer): Allocation ceiling in whole Rupiah (e.g., `5000000`).
   - `period` (String): `2026-06` (monthly) or `event:makrab` (per-event).
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.
   - Unique per (`organization_id`, `department_id`, `category_id`, `period`) — no duplicate allocation. **Implementation note:** `department_id`/`category_id` are nullable and PostgreSQL treats NULLs as distinct in unique constraints — use a unique index with `NULLS NOT DISTINCT` (PG 15+) so `(org, NULL, category, period)` can't be inserted twice.

8. **`RecurringTransactions` — Monthly Fixed Income/Expense Templates**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_.
   - `category_id` (UUID): FK to _ChartOfAccounts_ (e.g., "Sewa").
   - `department_id` (UUID, nullable): FK to _Departments_; `null` = org-level.
   - `type` (Enum): `INCOME` or `EXPENSE`.
   - `amount` (Integer): Template amount in whole Rupiah (e.g., `1000000`); DRAFT mode allows adjusting on confirm.
   - `description` (String): Label for generated entries (e.g., "Sewa Sekretariat").
   - `day_of_month` (Integer): Generation day, 1–28 (e.g., `1`).
   - `mode` (Enum): `AUTO` (posted directly) or `DRAFT` (treasurer confirms + adjusts amount).
   - `next_run_date` (Date): Next date the daily cron generates from this template.
   - `active` (Boolean): `false` = paused, nothing generated.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.

9. **`MonthlyClosings` — Month-End Close & Report Snapshots**
   - `id` (UUID): Primary Key.
   - `organization_id` (UUID): FK to _Organizations_.
   - `period` (String): The closed month (e.g., `2026-06`).
   - `app_balance` (Integer): Balance computed by the app at close.
   - `actual_balance` (Integer): Real cash + bank balance confirmed by the treasurer.
   - `adjustment_transaction_id` (UUID, nullable): FK to _Transactions_ — the "Penyesuaian Kas" entry if there was a gap; `null` = matched exactly.
   - `summary` (JSON): Report snapshot (totals per category/department, income statement) — locked months are served from this, never recomputed.
   - `closed_by_id` (UUID): FK to _Users_ — who closed the books.
   - `closed_at` (DateTime): When the period was locked.
   - `created_at` (DateTime): Row creation timestamp.
   - `updated_at` (DateTime): Last-update timestamp.
   - Unique per (`organization_id`, `period`) — a month closes once.

10. **`AuditLogs` — Immutable Change History (append-only)**
    - `id` (UUID): Primary Key.
    - `organization_id` (UUID): FK to _Organizations_.
    - `actor_id` (UUID): FK to _Users_ — who made the change.
    - `entity` (String): What was changed (e.g., `transaction`, `budget`, `member`, `closing`).
    - `entity_id` (UUID): ID of the changed record.
    - `action` (Enum): `CREATE`, `UPDATE`, `APPROVE`, `REJECT`, `CONFIRM_INCOME`, `VOID`, `ROLE_CHANGE`, `CLOSE_PERIOD`.
    - `before` (JSON, nullable): Snapshot of changed fields before (e.g., `{"amount": 1000000}`); `null` on create.
    - `after` (JSON, nullable): Snapshot after (e.g., `{"amount": 900000}`).
    - `created_at` (DateTime): When it happened.
    - Append-only — rows are never updated or deleted; this table backs every "audit-logged" statement in this PRD (edits, income amount corrections, budget changes, role changes).

```mermaid
erDiagram
    USERS ||--o{ ORG_MEMBERS : "belongs to orgs via"
    USERS ||--o{ ORGANIZATIONS : "created"
    USERS ||--o{ TRANSACTIONS : "createdBy"
    USERS |o--o{ TRANSACTIONS : "approvedBy"
    ORGANIZATIONS ||--o{ ORG_MEMBERS : "has members"
    ORGANIZATIONS ||--o{ DEPARTMENTS : "has (optional)"
    ORGANIZATIONS ||--o{ CHART_OF_ACCOUNTS : "has categories"
    ORGANIZATIONS ||--o{ TRANSACTIONS : "records"
    ORGANIZATIONS ||--o{ BUDGETS : "allocates"
    DEPARTMENTS |o--o{ ORG_MEMBERS : "assigned to"
    DEPARTMENTS |o--o{ TRANSACTIONS : "tagged on"
    DEPARTMENTS |o--o{ BUDGETS : "scopes"
    CHART_OF_ACCOUNTS ||--o{ TRANSACTIONS : "categorizes"
    CHART_OF_ACCOUNTS |o--o{ BUDGETS : "scopes"
    TRANSACTIONS |o--o| TRANSACTIONS : "reversalOf (void)"
    ORGANIZATIONS ||--o{ RECURRING_TRANSACTIONS : "schedules"
    ORGANIZATIONS ||--o{ MONTHLY_CLOSINGS : "closes books"
    CHART_OF_ACCOUNTS ||--o{ RECURRING_TRANSACTIONS : "categorizes"
    DEPARTMENTS |o--o{ RECURRING_TRANSACTIONS : "tagged on"
    RECURRING_TRANSACTIONS |o--o{ TRANSACTIONS : "generates"
    USERS ||--o{ MONTHLY_CLOSINGS : "closedBy"
    MONTHLY_CLOSINGS |o--o| TRANSACTIONS : "adjustment entry"
    ORGANIZATIONS ||--o{ AUDIT_LOGS : "records changes"
    USERS ||--o{ AUDIT_LOGS : "actor"
    ORG_MEMBERS |o--o| DEPARTMENTS : "leads (Coordinator)"

    USERS {
        uuid id PK
        string name
        string email UK
        string password_hash "nullable, null = Google OAuth"
        string image "nullable, profile photo"
        datetime email_verified "nullable"
        string telegram_chat_id UK "nullable, null = not linked"
        datetime created_at
        datetime updated_at
    }
    ORGANIZATIONS {
        uuid id PK
        string name
        string slug UK
        string type
        int opening_balance
        int approval_threshold
        uuid created_by_id FK
        datetime created_at
        datetime updated_at
    }
    ORG_MEMBERS {
        uuid id PK
        uuid user_id FK
        uuid organization_id FK
        enum role "ADMIN | TREASURER | MEMBER"
        uuid department_id FK "nullable"
        datetime created_at "join date"
        datetime updated_at
    }
    DEPARTMENTS {
        uuid id PK
        uuid organization_id FK
        string name
        int approval_threshold "nullable"
        uuid lead_member_id FK "nullable, Coordinator"
        datetime archived_at "nullable"
        datetime created_at
        datetime updated_at
    }
    CHART_OF_ACCOUNTS {
        uuid id PK
        uuid organization_id FK
        string name "unique per org"
        string icon "nullable"
        datetime archived_at "nullable"
        datetime created_at
        datetime updated_at
    }
    TRANSACTIONS {
        uuid id PK
        uuid organization_id FK
        uuid category_id FK
        int amount
        enum type "INCOME | EXPENSE"
        enum approval_status "PENDING | APPROVED | REJECTED"
        string receipt_url "nullable"
        datetime date
        uuid created_by_id FK
        uuid approved_by_id FK "nullable"
        datetime approved_at "nullable"
        string rejection_reason "nullable"
        uuid department_id FK "nullable"
        uuid reversal_of_id FK "nullable, unique"
        uuid recurring_id FK "nullable"
        datetime created_at
        datetime updated_at
    }
    BUDGETS {
        uuid id PK
        uuid organization_id FK
        uuid department_id FK "nullable"
        uuid category_id FK "nullable"
        int amount
        string period "2026-06 / event:name"
        datetime created_at
        datetime updated_at
    }
    RECURRING_TRANSACTIONS {
        uuid id PK
        uuid organization_id FK
        uuid category_id FK
        uuid department_id FK "nullable"
        enum type "INCOME | EXPENSE"
        int amount
        string description
        int day_of_month "1-28"
        enum mode "AUTO | DRAFT"
        date next_run_date
        boolean active
        datetime created_at
        datetime updated_at
    }
    MONTHLY_CLOSINGS {
        uuid id PK
        uuid organization_id FK
        string period "2026-06, unique per org"
        int app_balance
        int actual_balance
        uuid adjustment_transaction_id FK "nullable"
        json summary "report snapshot"
        uuid closed_by_id FK
        datetime closed_at
        datetime created_at
        datetime updated_at
    }
    AUDIT_LOGS {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        string entity "transaction | budget | member | closing"
        uuid entity_id
        enum action "CREATE | UPDATE | APPROVE | REJECT | CONFIRM_INCOME | VOID | ROLE_CHANGE | CLOSE_PERIOD"
        json before "nullable"
        json after "nullable"
        datetime created_at
    }
```

## 7. **Tech Stack**

The technology architecture chosen to build this platform quickly, modern, and with high performance. Frontend and backend live in **separate repositories**, connected by the OpenAPI contract:

**Backend repo:**

- **Runtime:** **Bun** — Fast JS/TS runtime, built-in test runner, quick installs.
- **API Framework:** **Hono v4** — Lightweight, Web Standards-based, OpenAPI 3.1 support via `@hono/zod-openapi` (interactive docs with Scalar).
- **Language:** **TypeScript** — Full type safety.
- **Database:** **PostgreSQL** — Relational, ACID, reliable for a ledger; all money columns are Integer (whole Rupiah).
- **ORM:** **Prisma** — Type-safe, migration system, mature relation handling.
- **Validation:** **Zod** — Runtime validation; schemas also feed the OpenAPI spec consumed by the frontend.
- **Auth:** **Better Auth** — Email + password registration/login **plus Google OAuth (social sign-in)**; JWT tokens (access + refresh), Argon2id hashing for password accounts. Google accounts skip passwords entirely (`password_hash` stays `null`, email pre-verified).
- **Notifications:** **Telegram Bot API** — Approval nudges via `sendMessage` (fire-and-forget, no queue): message + inline [Lihat & Setujui] button deep-linking to the approval page. Account linking via `t.me/<bot>?start=<token>`, handled by `POST /webhooks/telegram` (secret-token verified). Free, no rate concerns at this scale, no domain verification.
- **Email:** **Resend** — Password reset only (invites go via WhatsApp links, approval nudges via Telegram); requires a verified domain (SPF/DKIM/DMARC).
- **File Upload:** **Vercel Blob** — Receipt image storage.
- **Logging:** **Pino** (+ `hono-pino`) — Structured JSON logs per request (method, path, status, latency, userId/orgId); pretty-print in dev, streamed to Axiom in production.
- **Monitoring:** **Sentry** (error tracking) + **Axiom** (Pino log sink).
- **Scheduler:** **Railway cron** (daily) — generates transactions from due recurring templates; the only background job in the system.
- **Deployment:** **Railway + Docker** — Bun and PostgreSQL support, simple deploys for the API monolith.

**Frontend repo:**

- **Framework:** **React 19 + Vite** — Fast SPA with excellent mobile support.
- **Language:** **TypeScript** — Types for API responses derived from the backend's OpenAPI spec.
- **Styling & UI Components:** **Tailwind CSS v4** combined with **shadcn/ui**, plus `vaul` (bottom sheets) and `sonner` (toasts) for a mobile-native feel.
- **State Management:** **TanStack Query v5** (server state: caching, polling, refetch-on-focus) + **Redux Toolkit** (global UI state) — no data duplication.
- **Forms:** **React Hook Form + Zod** — Mobile-optimized forms.
- **Charts:** **Recharts** — Composable React charting library for cash flow trends, category breakdowns, and budget vs actual visuals; responsive and touch-friendly.
- **Receipt Capture:** Camera API with client-side auto-compression before upload.
- **Deployment:** Static asset hosting (separate from the backend), served over CDN.
