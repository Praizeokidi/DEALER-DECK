# StandBook: Launch and Operations Playbook

> **Purpose:** Everything needed to take the built software to a paying client and keep it running: deployment, releases, onboarding, support, incidents, money, legal and growth.
>
> **Who does what:** Items marked **[Claude]** can be produced or implemented by Claude. Items marked **[You]** need a human (the founder). Items marked **[Both]** need collaboration.
>
> Companion files: `BUILD_PLAN.md`, `PRODUCT_SPEC.md`, `HOW_TO_FIX_SHORTCOMINGS.md`.

---

## 1. Launch Stages and Gates

| Stage | Meaning | Gate to move on |
|---|---|---|
| **A. Validate** | Interviews + Sheets prototype (BUILD_PLAN Phase 0) | 3 dealers use it 2 weeks unprompted; 2 pay |
| **B. Private alpha** | Hosted app, 1-2 friendly dealers, you onboard personally | Zero data loss, dealer logs in weekly for 4 weeks |
| **C. Paid pilot** | 3-5 paying dealers, manual payment | 3 still active after 60 days, support load manageable |
| **D. Public launch** | Open sign-up, automated billing | Restore test passed, legal review done, runbook tested |
| **E. Growth** | Referrals, new features on demand | Retention and revenue targets (section 14) |

**Rule:** Never skip a gate. A failed gate means fix, repeat, or stop.

---

## 2. Environments and Infrastructure [Both]

### 2.1 Environments

| Environment | Purpose | Data | Deployed from |
|---|---|---|---|
| Local | Development | Fake seed data | Developer machine |
| Staging | Testing releases, demo to dealers | Fake data only | `main` branch, automatic |
| Production | Real clients | Real client data | Tagged release, manual approval |

**Rule:** Real client data never goes to staging or local machines.

### 2.2 Hosting checklist
- Choose a provider with a nearby or reliable region, predictable pricing, and managed PostgreSQL. Compare monthly cost in naira, and check how billing works for the founder (dollar card access).
- Components: app container, managed PostgreSQL with automated backups, S3-compatible object storage for photos, email provider, error tracker, uptime monitor.
- Domain name and SSL (HTTPS everywhere, HSTS enabled).
- Secrets stored in the platform's secret manager, never in the repo.
- Keep a document listing every account, login owner, and billing method (`docs/ACCOUNTS.md`, stored outside the repo in a password manager).

### 2.3 Infrastructure as code [Claude]
- `Dockerfile` and `docker-compose.yml` for local use.
- A deployment script or CI workflow that builds, tests, and deploys.
- A `docs/DEPLOY.md` that a stranger could follow to rebuild the system from nothing.

---

## 3. CI/CD and Release Process [Claude + You]

### 3.1 Pipeline (on every pull request)
1. Lint (`ruff`, `black --check`)
2. Type check (`mypy app/services`)
3. Run all tests with coverage (services coverage at least 90%)
4. Dependency vulnerability scan
5. Build the Docker image

### 3.2 Release steps
1. Merge to `main`: auto-deploy to staging.
2. Run the staging smoke checklist (section 3.3).
3. Create a version tag (`v1.2.0`) and changelog entry.
4. Founder approves production deploy.
5. Deploy during a quiet window (early morning, not Friday afternoon).
6. Run the post-deploy checks. Watch error tracker for 30 minutes.
7. If errors spike, **roll back** (section 3.5).

### 3.3 Staging smoke checklist
- [ ] Sign up and log in as owner
- [ ] Add a car with a photo from a phone
- [ ] Add a document and see the countdown
- [ ] Add a cost, add a staff cost, approve it
- [ ] Record a sale with trade-in; check profit label
- [ ] Log in as staff: confirm no cost or profit visible anywhere
- [ ] Import the sample Excel file
- [ ] Trigger the alert job and confirm an email arrives
- [ ] Export data

### 3.4 Database migrations (critical for live clients)
- Every migration must be **backward compatible** with the previous app version (add columns as nullable first, backfill, then enforce).
- Test each migration on a **copy of production-sized data** before release.
- Take a manual backup immediately before any production migration.
- Never run destructive migrations (drop column/table) in the same release that stops using it. Do it one release later.

### 3.5 Rollback plan
- Keep the previous image tagged and deployable in under 10 minutes.
- If a migration was applied, use the pre-migration backup or a prepared down-migration.
- Record every rollback in the incident log (section 9).

### 3.6 Versioning
Semantic versioning: `MAJOR.MINOR.PATCH`. Keep `CHANGELOG.md` in plain language so clients can read what changed.

---

## 4. Monitoring and Alerts [Claude]

| What | Tool | Alert when |
|---|---|---|
| Site up | Uptime monitor (ping `/health` every minute) | Down for 2 minutes → SMS/WhatsApp to founder |
| Errors | Error tracker (e.g. Sentry) | New error type, or spike in volume |
| Scheduler | `job_runs` table check | Daily alert job did not run by 08:00 |
| Email delivery | Provider dashboard | Bounce rate above 5% |
| Database | Provider metrics | Storage above 80%, connections near limit |
| Disk/storage | Provider metrics | Photos storage above 80% of plan |
| Backups | Backup script report | Any failed backup |

**Never log** costs, prices, profits, ID images, or personal data. Scrub them before logs are written.

---

## 5. Backups and Disaster Recovery [Both]

### 5.1 Policy
- Database: automated daily backup plus a manual backup before migrations. Keep 14 daily and 8 weekly copies.
- Photos and receipts: storage versioning or daily copy to a second location/bucket.
- Backups encrypted, stored in a different account or region from production.

### 5.2 Targets
- **RPO** (maximum data loss): 24 hours.
- **RTO** (maximum downtime): 4 hours.

### 5.3 Restore test (mandatory, quarterly and before public launch) [Both]
1. Restore the latest backup into a clean staging environment.
2. Log in, open a known car, confirm costs, sales and photos match.
3. Record the time taken and any problems in `docs/RESTORE_TESTS.md`.

A backup that has never been restored is not a backup.

### 5.4 Disaster scenarios
| Scenario | Response |
|---|---|
| Server down | Redeploy from image; check provider status; notify clients if over 30 minutes |
| Database corrupted | Restore the latest backup; tell affected clients exactly what window of data may be lost |
| Accidental client deletion | Restore from soft delete (30 days) first; backup only if needed |
| Provider account locked | Keep exports and a secondary provider plan; recovery contacts documented |
| Founder unavailable | A trusted second person has emergency access to accounts via password manager sharing |

---

## 6. Security Operations [Both]

- **Access:** two-factor authentication on every provider account (hosting, domain, email, payments, GitHub).
- **Secrets:** rotate keys if anyone leaves or a leak is suspected.
- **Dependencies:** monthly dependency update and vulnerability scan.
- **Penetration check:** before public launch, run an automated scan and have a technically skilled person attempt common attacks (authorisation bypass between organisations, staff reaching owner data, file upload abuse).
- **Access logs:** retain owner-visible audit logs; retain server access logs for 90 days without personal financial data.
- **Data breach plan** (NDPA 2023): detect, contain, assess what data was exposed, notify the Nigeria Data Protection Commission and affected clients within the legally required window (confirm the current timeline with your lawyer), document everything. Keep a pre-written client notice template in `docs/BREACH_TEMPLATE.md`.

---

## 7. Legal and Business Setup [You]

Complete before the first paid client:

- [ ] **Register the business** (CAC) and get a TIN. Confirm tax obligations with an accountant (VAT on software subscriptions, company income tax).
- [ ] **Business bank account** to receive payments.
- [ ] **Terms of Service** and **Privacy Policy** drafted from the BUILD_PLAN drafts and **reviewed by a Nigerian lawyer.**
- [ ] **NDPA 2023 compliance:** determine whether registration as a data controller/processor is required, appoint someone responsible for data protection, document your lawful basis and retention periods, and prepare a data processing agreement for clients (the dealer is the controller of their buyers' data; you are the processor).
- [ ] **Client agreement** (one page): service description, price, payment terms, data ownership (client owns their data), uptime expectations (no guarantees at first), cancellation and data export rights.
- [ ] **Receipt and sales agreement templates** reviewed by a lawyer before removing the "template" label.
- [ ] **Trademark and name check** for the product name; secure the domain and social handles.
- [ ] **Insurance** (optional): professional indemnity or cyber cover when revenue justifies it.

---

## 8. Pricing and Billing [You, with Claude's models]

### 8.1 Pricing tests (during stages B and C)
Test two or three of these with real dealers rather than guessing:
- Annual prepay at a discount
- Monthly subscription
- One-time setup fee + low annual fee
- Free papers tracker, paid cost and profit module

Record each dealer's reaction in a simple sheet: offer shown, response, price accepted.

### 8.2 Unit economics worksheet [Claude]
Claude builds a spreadsheet with:
- Monthly fixed costs: hosting, database, storage, email, error tracking, domain, tools (convert dollar costs at a current exchange rate and a stressed rate, e.g. 20% weaker naira)
- Variable cost per client: storage, emails, payment fees
- Support time cost per client per month
- **Break-even number of clients** at each price
- Runway: months of costs covered by current cash

### 8.3 Collecting payment
- **Stage C:** bank transfer with a manual receipt. No billing code.
- **Stage D:** integrate Paystack or Flutterwave once at least two clients have paid manually. Plans by number of cars. Grace period (7 days) before restricting access. Never delete data for non-payment; switch to read-only and allow export.
- Keep a simple invoice and receipt record for tax purposes.

---

## 9. Support and Incident Management

### 9.1 Support channels
- WhatsApp Business number (primary for Nigerian dealers) and a support email.
- In-app Help screen with `Contact support`.
- Published hours (e.g. Mon-Sat, 9:00-18:00 WAT) and response target: **first reply within 4 working hours**, critical issues (cannot log in, data missing) within 1 hour.

### 9.2 Ticket handling
1. Log every issue in a simple tracker (sheet or issue board): date, client, description, severity, status.
2. Classify severity:
   - **S1 Critical:** system down, data loss, data exposure → drop everything.
   - **S2 Major:** a key feature broken for one or more clients.
   - **S3 Minor:** cosmetic or has a workaround.
   - **S4 Request:** feature idea (log for the roadmap).
3. Reply, fix, confirm with the client, close.
4. Review tickets weekly for patterns. Repeated questions become Help screen content or UI fixes.

### 9.3 Incident runbook (S1)
1. Acknowledge internally and start an incident note with timestamps.
2. Check uptime monitor, error tracker, provider status page.
3. Contain: roll back the last release if it coincides with the problem.
4. Communicate: message affected clients within 30 minutes ("We are aware, working on it, next update at {time}").
5. Resolve and verify using the smoke checklist.
6. Post-incident review within 3 days: cause, impact, fix, prevention. Store in `docs/INCIDENTS.md`.
7. If personal data was exposed, follow the breach plan in section 6.

### 9.4 Support boundaries
State clearly in the client agreement what you will and will not do (e.g. data entry on their behalf is a paid extra).

---

## 10. Client Onboarding Playbook [You, Claude drafts materials]

### 10.1 Before the first call
- Send the Excel template and a one-page "what to prepare" list: car list, document expiry dates, staff names and phone numbers.
- Agree on the champion: one person on the stand who learns the system first.

### 10.2 Day 0: Setup (60-90 minutes, in person or video)
- [ ] Create the account, set the business name, PIN lock.
- [ ] Import the Excel list; fix errors together.
- [ ] Add documents with expiry dates for the cars on the stand.
- [ ] Show the privacy promise and explain who can see what.
- [ ] Create staff accounts.
- [ ] Walk through: add a car, add a cost, approve a cost, record a sale, read the profit label.
- [ ] Test an expiry email by setting a document to expire in 7 days.

### 10.3 Week 1 check-ins
- **Day 1:** message: "Did the reminder email reach you? Any questions?"
- **Day 3:** review entries together: are costs being added? Any confusion with labels?
- **Day 7:** 15-minute call: what is working, what is annoying, any missed workflow (swap, co-owned car).

### 10.4 Activation definition (track it)
A client is **activated** when, within 14 days, they have at least 10 cars, at least 5 documents with expiry dates, and at least 5 cost entries.

### 10.5 Training materials [Claude]
- One-page quick-start card (print and phone image)
- 2-minute screen-recorded walkthroughs: add a car, add a cost, record a sale
- Staff cheat sheet: "What you can do, what you cannot see"

---

## 11. Acceptance Testing with a Real Dealer [Both]

Run before stage C and again before stage D.

**Method:** Give the dealer realistic tasks and watch silently on their phone. Do not help unless stuck for 60 seconds.

**Tasks**
1. Add a car with three photos.
2. Add an insurance document expiring in 20 days.
3. Add a repair cost without a receipt.
4. Record a sale with a deposit and a trade-in.
5. Explain what the profit label means in their own words.
6. Log in as staff and try to find the profit.
7. Import their real Excel list.

**Record:** time per task, errors, confusion, quotes. **Pass bar:** tasks 1-4 completed by the dealer without help, and task 5 explained correctly.

---

## 12. Go-to-Market [You, Claude drafts materials]

### 12.1 Who to target first
Stands of 20-150 cars with at least one staff member, an owner who is present daily, and who already complains about papers or losing track of costs. Test small stands separately.

### 12.2 Where to find them
- Car markets and dealer associations (ask the chairman or secretary for an introduction)
- Referrals from clearing agents, mechanics, auto-electricians, car-wash operators and insurance agents who serve dealers
- WhatsApp groups and Facebook groups for car dealers
- Walk-ins: visit stands on weekday mornings with a printed one-pager

### 12.3 Pitch (30 seconds)
> "Do you know which of your cars have papers expiring this month, and what each car on your stand has really cost you? StandBook sends a reminder before any paper expires, and shows what each car cost and what you made when it sold. Only you can see the money. Staff can't. I'll set it up for you for free for two weeks."

### 12.4 Demo script (5 minutes)
1. Show a stand with 20 demo cars and the Papers dashboard (red and amber).
2. Add a cost in 20 seconds.
3. Show a sold car with `Incomplete (2 estimated)` and explain the label.
4. Switch to a staff login: no costs visible.
5. Show the export button: "Your data stays yours."

### 12.5 Offer
Free two-week pilot, free Excel import, then a paid plan. Collect payment before extending beyond the pilot.

### 12.6 Materials [Claude]
One-page flyer, WhatsApp message template, demo data set, short pitch deck (only if needed), and a referral note ("Introduce a dealer, get one month free").

---

## 13. Product Feedback Loop [Both]

- **Weekly:** review support tickets and usage data; note the top 3 friction points.
- **Monthly:** call 2 clients, ask what they would pay more for and what they ignore.
- **Rule for new features:** build only if at least 3 paying clients ask for it or it fixes a retention problem. Log requests in a ranked list (`docs/FEATURE_REQUESTS.md`).
- **Usage metrics** (privacy-safe, aggregate counts only, never financial values): logins per week, cars added, costs added, sales recorded, alert emails opened, features used.

---

## 14. Metrics and Targets

| Metric | Definition | Target (first 6 months, adjust after real data) |
|---|---|---|
| Activation | % of new clients meeting section 10.4 within 14 days | 70%+ |
| Weekly active | Clients logging in at least once a week | 70%+ of paid clients |
| Retention (90-day) | Paid clients still active after 90 days | 80%+ |
| Churn reasons | Logged for every cancellation | 100% captured |
| Support load | Tickets per client per month | Under 2 |
| Time to first reply | Support response | Under 4 working hours |
| Paying clients | Count | 5 by end of stage C, 15 by month 6 (adjust) |
| MRR / revenue | Monthly recurring revenue | Above monthly fixed costs by break-even date |
| Uptime | Monthly | 99.5%+ |
| Data loss incidents | Count | 0 |

---

## 15. Cost Budget Template [You, Claude builds the sheet]

| Item | Monthly cost (₦) | Notes |
|---|---|---|
| Hosting (app) | | |
| Managed database | | |
| Object storage (photos) | | Grows with clients |
| Email provider | | |
| Error tracking / uptime | | |
| Domain and SSL | | Annual cost / 12 |
| Payment fees | | % of revenue |
| WhatsApp Business / SMS | | Only when added |
| Accountant / legal (amortised) | | |
| Tools and subscriptions | | |
| **Total** | | |

Review quarterly against the exchange rate. Keep at least 3 months of fixed costs in reserve.

---

## 16. Roadmap After Launch (only on demand)

Review quarterly. Priority order, subject to client demand:
1. Cash book beyond blind count and balances reminders
2. Shareable car card (with watermark for marketing)
3. WhatsApp reminders (after approval and per-message cost model)
4. Consignment and payouts
5. Handover checklist and PDF agreements
6. Document OCR from photos
7. Multi-stand / branch support
8. Native mobile app (only if the web app limits growth)

---

## 17. Master Pre-Launch Checklist (Stage D)

**Product**
- [ ] BUILD_PLAN Phases 1-5 "Done when" lists all pass
- [ ] PRODUCT_SPEC user stories US-1 to US-14 pass acceptance criteria
- [ ] Staff data-leak crawl test passes
- [ ] Offline quick-add tested on a low-end Android on slow data

**Operations**
- [ ] Production environment live with HTTPS
- [ ] Monitoring and alerts firing to the founder's phone
- [ ] Backup restore test passed and recorded
- [ ] Rollback tested once
- [ ] Incident runbook read by everyone involved

**Legal and business**
- [ ] Business registered, bank account open, tax advice taken
- [ ] Terms, privacy policy, client agreement lawyer-reviewed
- [ ] NDPA 2023 obligations confirmed with the lawyer
- [ ] Breach response template ready

**Commercial**
- [ ] Pricing validated by real payments
- [ ] Payment collection working (manual or Paystack/Flutterwave)
- [ ] Onboarding playbook and training materials ready
- [ ] Support WhatsApp number and email live
- [ ] Demo data and pitch ready

---

## 18. Prompts for Claude

**Deployment setup**
```
Read LAUNCH_AND_OPERATIONS.md sections 2-5. Produce: Dockerfile, docker-compose,
a CI workflow implementing section 3.1, scripts/backup.py and scripts/restore.py,
and docs/DEPLOY.md that a stranger could follow. Ask me for the hosting provider
before choosing provider-specific config.
```

**Unit economics sheet**
```
Read section 8.2 and 15. Build an Excel workbook (openpyxl) with the fixed and
variable cost tables, a naira-weakening stress scenario, support-time cost, and
break-even number of clients at three price points I can edit.
```

**Onboarding and marketing materials**
```
Read sections 10 and 12. Draft: the quick-start card, three screen-recording
scripts, the staff cheat sheet, a one-page flyer, the WhatsApp outreach message,
and the demo data seed script. Plain Nigerian business English, short sentences.
```

**Legal drafts for lawyer review**
```
Read section 7. Draft a privacy policy, terms of service, a one-page client
agreement and a data processing agreement aligned with NDPA 2023. Mark every
document "DRAFT FOR LAWYER REVIEW" and list the questions I should ask the lawyer.
```

**Pre-launch audit**
```
Run the Master Pre-Launch Checklist in section 17 against the repo and docs. For
each line mark PASS, FAIL or HUMAN-ONLY with evidence. List blockers first.
```
