# StandBook: Architecture, Prompts and Build Plan

> **Purpose of this file:** This is the single source of truth Claude follows to build the project from start to finish. Read it fully at the start of every session. Save it in the repo root as `CLAUDE.md` (for Claude Code) or `BUILD_PLAN.md`. Companion file: `HOW_TO_FIX_SHORTCOMINGS.md`.

---

## 0. How Claude Must Work (read first, every session)

1. **Build phase by phase.** Never start a phase until the previous phase's "Done when" checklist passes.
2. **Ask before adding any dependency** not listed in section 3.
3. **All business rules live in `app/services/`** and have unit tests. No business logic in routers or templates.
4. **Money is stored as integer kobo** (never floats). Use `Decimal` only for display and rate maths.
5. **Every create/update/delete on money, documents, or sales is written to `audit_log`.** Soft delete only.
6. **Owner-only data is enforced in the service layer**, not just hidden in the UI. Staff must never receive cost, profit or totals, even through the API.
7. **Every profit figure carries a completeness label** (see section 6). Never display a bare profit number.
8. **Keep changes small.** One feature per commit, with tests. Run the full test suite before declaring anything done.
9. **At the end of each task, report:** what was built, what tests were added, what is not done, and any assumption made. If a requirement is ambiguous, ask one concise question rather than guess.
10. **Do not build anything in the "Deferred" list (section 9)** unless the owner explicitly asks.

---

## 1. Product Definition

**Product:** A hosted, mobile-first web app for Nigerian car dealers to track inventory papers (expiry), true cost per car, and profit per sale, with honest reliability labels.

**Users**
- **Owner:** sees everything (costs, prices, profit, approvals).
- **Staff:** adds cars and photos, submits costs (pending approval), records cash counts. Cannot see cost totals, profit, or purchase price.

**Positioning:** "Know what every car on your stand really cost you, how long it has been sitting, and how much you made when it sold."

**Entry product:** Papers tracker (document expiry reminders). Upsell: cost and profit ledger.

**Target stand size:** test 10-30 and 30-150 cars separately.

---

## 2. Phases at a Glance

| Phase | Name | Output | Done when |
|---|---|---|---|
| 0 | Validate | Interview notes + Google Sheets prototype | 3 dealers use it 2 weeks unprompted; 2 pay |
| 1 | Foundation + Papers Tracker | Auth, inventory, documents, expiry alerts | A dealer imports 50 cars and receives a real reminder |
| 2 | Cost and Profit Wedge | Costs, confidence labels, sales, profit, days-on-stand | Dealer sees honest profit on a sold car |
| 3 | Real-world Deals | Part-exchange, co-owned stock, brokers, overhead allocation | A real swap deal is entered end to end |
| 4 | Control | Staff roles, approvals, blind cash count, audit viewer | Staff account cannot reach any cost/profit |
| 5 | Trust and Launch | Export/delete, privacy, backups, billing, legal docs | First paying customer onboarded |
| 6 | Growth (only on demand) | Share card, cash book, consignment, WhatsApp, OCR | Paying customers request it |

**Phase 0 is not code-heavy.** Claude's job there is to produce the interview script, the Sheets layout, and the analysis template (section 4).

---

## 3. Architecture

### 3.1 Stack (approved dependencies)

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.12 | |
| Web framework | FastAPI | |
| Templates | Jinja2 + HTMX + Alpine.js | Server-rendered, no heavy JS build |
| Styling | Tailwind via CDN for dev, compiled CSS for production | Mobile-first |
| ORM / migrations | SQLAlchemy 2.x + Alembic | |
| Database | PostgreSQL in production; SQLite for local dev and tests | Keep SQL portable |
| Background jobs | APScheduler (in-process) with a persisted `job_runs` table | Catch-up logic required |
| Auth | Session cookies, `argon2-cffi` password hashing, optional PIN | |
| Email | SMTP via provider (Resend, Brevo, or similar) behind an interface | |
| Files / images | S3-compatible storage behind a `StorageBackend` interface; local disk in dev | Pillow for resize |
| Excel | `openpyxl` | Import and export |
| Tests | `pytest`, `pytest-cov`, `httpx` | |
| Lint / format | `ruff`, `black`, `mypy` (on `services/`) | |
| Deploy | Docker + a small VPS or managed platform | Choose hosting for cost in naira terms |

### 3.2 Layered design

```
Browser / Phone (HTMX pages, offline-tolerant quick-add queue)
        |
FastAPI routers (thin: parse input, call service, render)
        |
Service layer  <-- ALL business rules, permissions, audit writes
        |
Repository / SQLAlchemy models
        |
PostgreSQL (SQLite in dev)        StorageBackend (photos, receipts)
        |
Scheduler: expiry alerts, aging alerts, backups  -->  Notifier (email now, WhatsApp later)
```

### 3.3 Project structure

```
standbook/
├── CLAUDE.md                # this file
├── HOW_TO_FIX_SHORTCOMINGS.md
├── app/
│   ├── main.py
│   ├── core/                # config, security, db session, permissions, money utils
│   ├── models/              # SQLAlchemy models
│   ├── schemas/             # Pydantic
│   ├── routers/             # auth, vehicles, documents, costs, sales, review, settings
│   ├── services/            # expiry.py, costs.py, profit.py, sales.py, overhead.py,
│   │                        # permissions.py, import_export.py, alerts.py, audit.py
│   ├── jobs/                # scheduler + catch-up runner
│   ├── notifiers/           # base.py, email.py (whatsapp.py later)
│   ├── storage/             # base.py, local.py, s3.py
│   ├── templates/           # Jinja + HTMX partials
│   └── static/
├── migrations/
├── tests/
│   ├── unit/                # services: expiry, profit, overhead, permissions
│   ├── integration/         # routes, role enforcement
│   └── fixtures/            # sample Excel files, seed data
├── scripts/                 # seed.py, backup.py, export_all.py
├── docs/                    # privacy.md, user_guide.md, interview_notes/
├── Dockerfile
└── docker-compose.yml
```

### 3.4 Core data model

All tables include `id`, `org_id`, `created_at`, `updated_at`, `deleted_at` (soft delete). Every query filters by `org_id` (multi-tenant from day one).

| Table | Key fields |
|---|---|
| `organizations` | name, plan, timezone (default Africa/Lagos), currency (NGN) |
| `users` | email/phone, password_hash, role (`owner`/`staff`), pin_hash, active |
| `vehicles` | vin, plate, make, model, year, colour, mileage, source_type (`tokunbo`/`nigerian_used`/`consigned`/`trade_in`), status (`incoming`/`reconditioning`/`ready`/`reserved`/`sold`), asking_price_kobo, acquired_on, quick_flip (bool) |
| `vehicle_owners` | vehicle_id, party_id, share_percent (co-owned stock; default one row at 100) |
| `vehicle_photos` | vehicle_id, storage_key, sort_order (max 6) |
| `document_types` | name, default_alert_days (e.g. 30, 7), org-editable |
| `vehicle_documents` | vehicle_id, type_id, number, issue_date, expiry_date, file_key |
| `vehicle_costs` | vehicle_id, category (`purchase`/`clearing`/`transport`/`repair`/`paint`/`tyres`/`commission`/`other`), amount_kobo, **confidence** (`confirmed`/`estimated`/`verbal`), vendor_party_id, incurred_on, receipt_key, fx_rate (nullable), foreign_amount (nullable), approval_status (`approved`/`pending`/`rejected`), submitted_by, shared_bill_id (nullable) |
| `shared_bills` | total_kobo, description, allocation JSON |
| `parties` | name, phone, type (`buyer`/`seller`/`broker`/`vendor`), id_file_key (optional) |
| `sales` | vehicle_id, buyer_id, sale_price_kobo, sold_on, broker_id, trade_in_vehicle_id (nullable), trade_in_value_kobo, checklist_json (cost checklist answers), status |
| `payments` | sale_id, amount_kobo, method (`cash`/`transfer`), paid_on, reference |
| `overhead_entries` | month, category, amount_kobo |
| `cash_counts` | date, counted_kobo (entered blind), expected_kobo (filled after), variance_kobo, counted_by, signed_off_by |
| `alerts` | vehicle_id, document_id, threshold_days, channel, sent_at, acknowledged_at |
| `job_runs` | job_name, ran_at, status (used for catch-up logic) |
| `audit_log` | user_id, entity, entity_id, action, old_json, new_json, at, ip |

---

## 4. Phase 0: Validate (little code)

**Claude's tasks**
1. Write the interview script (use the questions in `HOW_TO_FIX_SHORTCOMINGS.md`) and a one-page notes template in `docs/interview_notes/TEMPLATE.md`.
2. Design a **Google Sheets prototype** with tabs: `Cars`, `Costs` (with a `Confidence` dropdown), `Sales`, `Papers` (expiry with conditional formatting: green >30 days, amber ≤30, red ≤7, black expired), `Dashboard` (cars on stand, capital tied up, cars over 60 days, month profit with incomplete count).
3. Write a short **usage-tracking checklist**: rows entered per dealer per week, to test voluntary use.
4. Produce a one-page **pilot offer** the owner can send to dealers.

**Gate to proceed:** meets the "Validation" table in `HOW_TO_FIX_SHORTCOMINGS.md` (Fix 10). If dealers will not voluntarily enter costs, **stop and report**. Do not start Phase 1.

**Prompt to use**
```
Read CLAUDE.md. We are in Phase 0. Produce: (1) docs/interview_notes/TEMPLATE.md
with the interview script, (2) a Google Sheets prototype spec with exact tab names,
column headers, dropdown values, and formulas for the Dashboard tab, (3) a
two-week usage-tracking sheet, (4) a one-page pilot offer in plain Nigerian
business English. Do not write application code.
```

---

## 5. Phase 1: Foundation + Papers Tracker

### Tasks (in order)

**1.1 Scaffold**
- Create the structure in 3.3, `pyproject.toml`, `ruff`/`black`/`mypy` config, Dockerfile, `.env.example`, pre-commit hooks.
- `GET /health` returns 200. CI runs lint + tests.

**1.2 Database and migrations**
- Models for `organizations`, `users`, `vehicles`, `vehicle_photos`, `document_types`, `vehicle_documents`, `alerts`, `job_runs`, `audit_log`.
- First Alembic migration. Seed default document types: Insurance, Roadworthiness, Hackney Permit, Vehicle License, Proof of Ownership, Customs Papers (each with default alerts at 30 and 7 days).

**1.3 Auth**
- Owner sign-up creates an organization. Login with hashed password, session cookie, logout, optional PIN lock screen.
- Rate-limit login attempts. CSRF protection on forms.

**1.4 Inventory**
- Vehicle create/edit/list/search/filter by status. Phone-friendly quick-add form (plate, make, model, year, status).
- Photo upload: validate type (jpg/png/webp), resize to max 1600px, strip EXIF, max 6 per car, via `StorageBackend`.

**1.5 Documents and expiry logic (`services/expiry.py`)**
- Status function, pure and tested:
  - `valid`: more than 30 days left
  - `due_soon`: 8-30 days
  - `critical`: 0-7 days
  - `expired`: past expiry
  - Thresholds read from the document type, not hardcoded.
- Document create/edit with file upload. Dashboard page: counts per status and a sortable list, colour-coded.

**1.6 Alerts (`services/alerts.py`, `jobs/`)**
- Daily job at 07:00 Africa/Lagos. **Catch-up rule:** on startup and every hour, check `job_runs`; if a day was missed, run it now.
- One alert per document per threshold, never duplicated (unique constraint on document + threshold + channel).
- Email notifier behind a `Notifier` interface. Message lists the car, document, expiry date, days left.
- Alert acknowledgement endpoint.

**1.7 Excel import**
- Download a template. Upload to import vehicles and documents. Validate each row, return a clear error report (row number + reason), never partially import silently. Dry-run preview before commit.

**1.8 Audit log**
- `services/audit.py` with a decorator or helper used by every write.

### Done when (Phase 1)
- [ ] Owner can sign up, log in, add a car with photos on a phone.
- [ ] Importing a 50-row Excel file works; a bad row produces a precise error.
- [ ] Expiry status unit tests cover boundaries: exactly 30, 8, 7, 0, -1 days and per-type thresholds.
- [ ] A scheduled email arrives for a document hitting its 30-day and 7-day mark, with no duplicates after a restart.
- [ ] If the app is down at 07:00, the missed job runs after restart (test it).
- [ ] Test coverage on `services/` at least 90%.

### Prompt to use
```
Read CLAUDE.md. We are starting Phase 1. Work through tasks 1.1 to 1.8 in order,
one at a time. After each task: run the test suite, show me a summary of files
changed and tests added, then wait for my "continue". Do not add dependencies
beyond section 3.1 without asking. Business rules go in app/services/ with unit
tests. Money is integer kobo. Every write goes to audit_log.
```

---

## 6. Phase 2: Cost and Profit Wedge

### Tasks

**2.1 Costs (`services/costs.py`)**
- Add cost to a vehicle with: category, amount, **confidence** (`confirmed`/`estimated`/`verbal`), date, vendor, optional receipt photo.
- **Quick-add**: 3 fields (car, amount, category) with confidence defaulting to `estimated`. Target under 30 seconds.
- Offline-tolerant queue: the form stores submissions in the browser (IndexedDB) when offline and syncs on reconnect, with a visible "waiting to sync" badge. Server must accept idempotency keys to prevent duplicate entries.

**2.2 Shared bills**
- One bill split across several vehicles (equal split or custom amounts). Creates linked `vehicle_costs` rows. Editing the bill re-allocates.

**2.3 FX for imports**
- Optional foreign amount + exchange rate captured at payment; naira cost fixed at that rate and never revalued.

**2.4 Sales (`services/sales.py`)**
- Record a sale: buyer, price, date, deposit and balance via `payments`. Sale status: `deposit`, `part_paid`, `paid`.
- **Sale-time checklist (mandatory):** for each of Clearing, Repairs, Paint, Tyres, Transport, Commission the owner picks **"Cost added"** or **"None"**. Sale cannot close until all are answered. Answers stored in `checklist_json`.

**2.5 Profit (`services/profit.py`)**
- `total_cost = sum(approved costs)`; `profit = sale_price - total_cost - commission`.
- **Completeness label rules**
  - `Complete`: every cost `confirmed` and checklist answered.
  - `Incomplete (n estimated)`: any `estimated` or `verbal` costs; show count.
  - `Unverified`: no costs besides purchase, or checklist answered "None" everywhere on a reconditioned car.
- The UI and every export render profit as `₦X (label)`. A bare number is a bug.

**2.6 Days-on-stand**
- `days_on_stand = today - acquired_on` (stops at sold date). Flag 30/60/90 day aging on dashboard.

**2.7 Owner dashboard**
- Cars on stand, capital tied up (sum of costs on unsold cars), cars over 60 days, this month's profit with count of incomplete sales, balances owed by buyers.

### Done when (Phase 2)
- [ ] Unit tests prove profit and label for at least 10 scenarios (all confirmed, mixed, none, shared bills, FX, commission).
- [ ] A sale cannot be closed with an unanswered checklist item.
- [ ] Offline quick-add syncs without duplicates (test with repeated idempotency key).
- [ ] A real dealer enters 5 sold cars' history and sees labelled profit.

### Prompt to use
```
Read CLAUDE.md. Phase 1 is complete. Start Phase 2 tasks 2.1 to 2.7. First write the
unit tests for services/profit.py (including the completeness label rules in
section 6) and show them to me before implementing. Then implement. Profit must
never render without its label. Use integer kobo everywhere.
```

---

## 7. Phase 3: Real-World Deals

**3.1 Part-exchange.** A sale can include a trade-in: capture the traded car's details and negotiated value. This creates a new `vehicles` row (`source_type = trade_in`, status `incoming`) with a `purchase` cost equal to the trade-in value, and reduces the cash due on the sale. Both vehicles' histories link to the same sale.

**3.2 Co-owned stock.** `vehicle_owners` shares must total 100. Profit is split per share and shown to the owner per partner. Share edits are audited.

**3.3 Brokers.** Commission per party (buyer-side, seller-side), entered as cost category `commission` and linked to the broker party.

**3.4 Quick-flip flag.** Excluded from "cars in reconditioning" and aging alerts, included in profit reports.

**3.5 Overhead allocation (`services/overhead.py`).** Owner enters monthly overhead. Allocation = monthly overhead divided by total car-days on stand that month, applied per car per day. Profit view toggles between "before overhead" and "after holding cost". Never mutate stored costs; allocation is computed.

### Done when (Phase 3)
- [ ] A real swap from an interview is entered end to end and ledgers balance.
- [ ] A 60/40 co-owned car splits profit correctly (unit test with rounding to kobo; the remainder goes to the larger share).
- [ ] Overhead allocation tests for a month with cars arriving and leaving mid-month.

### Prompt to use
```
Read CLAUDE.md. Start Phase 3. Begin with part-exchange (3.1). Write the test
cases first, using this scenario: buyer pays N2,000,000 cash plus trades in a car
valued at N1,500,000 against a N3,500,000 car. Confirm the new stock record, both
cost ledgers, and the sale balance. Show me tests, then implement.
```

---

## 8. Phase 4 and 5: Control, then Trust and Launch

### Phase 4: Control

**4.1 Role enforcement (`services/permissions.py`)**
- Central `can(user, action, resource)` function. Staff can: add/edit vehicles, upload photos, manage documents, **submit** costs as `pending`, record cash counts. Staff cannot: see purchase price, cost totals, profit, sale price, other staff's pending costs, overhead, audit log.
- Services return **different schemas for staff and owner** (staff schemas have no cost fields at all).
- Test every endpoint with a staff session and assert no cost/profit fields appear in any response body or rendered HTML.

**4.2 Owner review list.** Daily queue of pending costs: approve, edit, or reject in one tap. Optional auto-approve limit per category (default off).

**4.3 Blind cash count.** Staff enters counted cash first; only then does the system reveal the expected figure and variance. Owner sign-off locks the day. Owner can trigger a random recount prompt.

**4.4 Audit viewer (owner only)** with filters by user, entity and date.

**Done when:** automated tests show a staff account cannot reach any cost, profit or total through the UI or API.

### Phase 5: Trust and Launch

**5.1 Privacy and data control**
- First-screen plain-language privacy statement. Owner pages: "Export all my data" (Excel + photos zip) and "Delete my account and data" (with confirmation and a grace period).
- Encrypt sensitive files at rest (ID images, receipts). Optional app PIN.

**5.2 Backups.** Daily database backup plus photo storage backup, retained for 14 days, with a **tested restore script** (`scripts/restore.py`). Document the restore steps in `docs/`.

**5.3 Security review.** Checklist: OWASP top 10, upload validation, rate limits, secure cookies, dependency audit, secrets not in repo, log scrubbing (no cost or ID data in logs).

**5.4 Legal.** Draft privacy policy and terms aligned with NDPA 2023, marked **"for lawyer review"**. Receipt and agreement templates labelled as templates. Make buyer ID capture optional with a consent line.

**5.5 Billing.** Do **not** build automated billing until two customers have paid manually. Then integrate Paystack or Flutterwave with annual or monthly plans and plan limits by car count.

**5.6 Onboarding.** Excel template, in-app checklist, demo data mode, short user guide in plain language, and an optional setup service.

**5.7 Observability.** Error tracking (Sentry or similar), uptime check, and structured logs.

**Done when:** a first paying dealer is onboarded, a restore test has passed, the security checklist is signed off, and the lawyer has reviewed the legal drafts.

### Prompt to use
```
Read CLAUDE.md. Start Phase 4. Implement services/permissions.py first. Then
write a test that logs in as staff and crawls every route, failing if any response
contains cost, profit, price or total fields. Fix every failure at the service
layer, not the template. Report the list of endpoints tested.
```

---

## 9. Deferred (do not build unless the owner asks)

- Shareable car card and WhatsApp catalogue posting
- Full daily/weekly cash book beyond the blind cash count
- Consignment payouts, handover checklist, PDF sales agreements
- WhatsApp and SMS alerts (add only after paying customers; needs API approval and per-message cost)
- OCR for documents, lead/buyer tracking, multi-stand, GPS integration
- Approval workflows beyond the owner review list, roles beyond owner and staff
- Native mobile apps

---

## 10. Non-Functional Requirements

- **Performance:** dashboard under 1 second with 1,000 vehicles; list pages paginated.
- **Mobile-first:** every screen usable at 360px width; tap targets at least 44px.
- **Slow networks:** compress images client-side before upload, show progress, retry failed uploads.
- **Money:** integer kobo, `₦` display with thousands separators, DD/MM/YYYY dates, `Africa/Lagos` timezone.
- **Security:** argon2 hashing, CSRF, secure + HttpOnly cookies, upload type and size limits, per-org data isolation tested.
- **Data safety:** soft delete, audit log, tested restore.
- **Accessibility and language:** plain English, short labels, large text option.

---

## 11. Testing Standards

- **Unit tests are mandatory** for: expiry status, alert de-duplication and catch-up, profit and label rules, overhead allocation, co-owner splits, part-exchange, permissions.
- **Integration tests** for each router, including multi-tenant isolation (org A can never read org B).
- **Property-style tests** for money rounding: allocations must always sum exactly to the total in kobo.
- **Fixtures:** keep realistic Nigerian sample data (plates, makes, tokunbo costs in ₦).
- **CI gate:** lint, type-check `services/`, and tests must pass before merge.

---

## 12. Prompt Library (copy and paste)

**Session start**
```
Read CLAUDE.md fully. Tell me which phase and task we are on, what is already
done, and what you will do next. Do not write code until I confirm.
```

**Feature request**
```
Implement task <number> from CLAUDE.md. Write the tests first for any business
rule, show me the test list, then implement. Update the audit log for every write.
Summarise files changed and any assumptions at the end.
```

**Review request**
```
Review the code changed in the last commit against CLAUDE.md section 0 and the
relevant phase. List violations: business logic outside services, float money,
missing audit writes, staff data leaks, missing profit labels, unlisted
dependencies. Fix them.
```

**Bug report**
```
Bug: <describe>. First write a failing test that reproduces it. Then fix it at the
service layer. Run the full suite and report.
```

**Phase gate check**
```
Check the "Done when" list for Phase <n> against the current repo. For each item
mark PASS or FAIL with evidence (test name or manual step). Do not start the next
phase unless everything passes.
```

**Security pass**
```
Audit the project against the Phase 5.3 security checklist. Produce a table of
findings with severity and a fix for each. Fix critical and high items.
```

---

## 13. Open Questions to Confirm Before Phase 1

1. Wedge confirmed: **cost and profit with honest completeness**, or cash book and balances owed?
2. Hosting choice and monthly budget (in naira)?
3. Single stand per organization for v1, confirmed?
4. Are email alerts enough for the pilot, or must the first release include WhatsApp (and who pays for it)?
5. Who is the first pilot dealer, and has Phase 0 passed?
6. Final product name and domain?

---

## 14. Definition of Success

| Milestone | Measure |
|---|---|
| Phase 0 | 2 dealers pay for the Sheets pilot and still use it in week 4 |
| Phase 1 | A dealer receives a real expiry reminder and acts on it |
| Phase 2 | A dealer says the profit figure matched their own estimate within a reasonable margin, and the label correctly warned of gaps |
| Phase 5 | 5 paying dealers, with logins weekly, and zero data-loss incidents |
