# StandBook: Product Specification

> **Purpose:** Defines exactly what the user sees and does, so Claude builds the interface without guessing. Companion to `BUILD_PLAN.md` (how to build), `HOW_TO_FIX_SHORTCOMINGS.md` (why decisions were made) and `LAUNCH_AND_OPERATIONS.md` (how to ship and run).
>
> **Rule for Claude:** If a screen, field, message or behaviour is not defined here, ask before inventing it. When this file conflicts with `BUILD_PLAN.md`, stop and report the conflict.

---

## 1. Design Principles

1. **Phone first.** Design at 360px width. Desktop is a stretched version, not the target.
2. **Fewest taps.** Adding a car or a cost must take under 30 seconds.
3. **Plain English.** No jargon. Short labels. Naira shown as `₦1,500,000`.
4. **Honest numbers.** Profit never appears without its completeness label.
5. **Calm colour language.** Green = fine, Amber = act soon, Red = act now, Grey = no data. Never rely on colour alone: always pair with a word or icon.
6. **Forgiving.** Every destructive action asks for confirmation and can be undone for 30 days (soft delete).
7. **Works on weak data.** Show cached lists, queue entries offline, show clear "waiting to sync" states.

---

## 2. Users and Permissions

| Capability | Owner | Staff |
|---|---|---|
| Add/edit cars, photos | Yes | Yes |
| Add/edit documents and expiry dates | Yes | Yes |
| See asking price | Yes | Yes |
| See purchase price, costs, totals, profit | Yes | **No** |
| Submit a cost | Yes (auto-approved) | Yes (goes to "Pending") |
| Approve/reject costs | Yes | No |
| Record a sale | Yes | No (can record a "Reserved/deposit" note only) |
| Cash count | Yes | Yes (blind) |
| Overhead, audit log, settings, export, delete account | Yes | No |
| Manage staff accounts | Yes | No |

**Navigation differs by role.** Staff never see menu items for money screens (the server must also block them).

---

## 3. Navigation Map

### Owner (bottom tab bar on phone)
`Home` | `Cars` | `Add` (centre button) | `Review` | `More`

- **Home:** dashboard
- **Cars:** inventory list
- **Add:** quick actions sheet (Add car, Add cost, Add document, Record sale)
- **Review:** pending costs and alerts (badge shows count)
- **More:** Papers, Sales, Overhead, Cash count, Staff, Settings, Export, Help

### Staff
`Cars` | `Add` | `Papers` | `Cash` | `More`

---

## 4. Screens

Each screen lists: purpose, content, actions, empty state, errors.

### 4.1 Sign Up (owner)
- **Fields:** Business name, your name, phone or email, password (min 8), confirm.
- **Above the button, the privacy promise** (see section 8).
- **Action:** `Create my stand`. Then goes to the Onboarding Checklist.
- **Errors:** "That email is already registered. Log in instead." / "Password must be at least 8 characters."

### 4.2 Log In
- Fields: email or phone, password. `Forgot password?` link. After inactivity (10 min), if PIN enabled, show PIN screen.
- **Error:** "Email or password is not correct." (Never say which one.) After 5 failed attempts: "Too many tries. Wait 10 minutes and try again."

### 4.3 Onboarding Checklist (owner, first login)
Checklist card on Home until complete:
1. Add your first car (or import from Excel)
2. Add a document with an expiry date
3. Choose how you get reminders (email)
4. Add a staff member (optional)
5. Read how your data is protected

Each item is a tappable row with a tick when done. Dismissible after items 1-3.

### 4.4 Home Dashboard (owner)
**Top row, 4 stat tiles (tap to open filtered list):**
- `Cars on stand` (count)
- `Papers needing action` (expired + critical count, red if >0)
- `Cars over 60 days` (count, amber if >0)
- `Money tied up` (sum of costs on unsold cars, with label "based on recorded costs")

**Below:**
- `This month` card: cars sold, profit total with label e.g. `₦2,400,000 (3 sales incomplete)`
- `Balances owed to you` card: total and top 3 debtors
- `Needs attention` list: up to 5 items (expired paper, pending costs, aging car), each tappable.

**Empty state:** "No cars yet. Add your first car or import your list." with two buttons.

### 4.5 Cars List
- Search box (plate, VIN, make, model). Filter chips: `All`, `Incoming`, `Reconditioning`, `Ready`, `Reserved`, `Sold`.
- **Card per car:** first photo (placeholder if none), `Make Model Year`, plate, status pill, `Day X on stand`, asking price, and a small paper-status dot (worst status among its documents).
- Owner cards also show `Cost so far ₦X` in small text with a confidence icon. **Staff cards omit this.**
- Sort: newest, longest on stand, status.
- Pagination: load 20 at a time ("Load more").
- **Empty state:** "No cars match. Clear filters."

### 4.6 Add Car (quick-add)
**Step 1 (required, one screen):**
- Plate number, Make (dropdown with search plus "Other"), Model, Year, Status (default `Incoming`).
- Button: `Save`. Button: `Save and add photos`.

**Optional section (collapsed):** VIN, colour, mileage, source type (Tokunbo / Nigerian-used / Consigned / Trade-in), date acquired (default today), asking price.

**Validation**
- Plate required; duplicates flagged: "A car with this plate already exists. View it or save anyway?"
- Year between 1980 and current year + 1.

### 4.7 Car Detail
Header: photo carousel (swipe), make/model/year, plate, status (tap to change), `Day X on stand`.

**Tabs:**
1. **Overview:** specs, asking price (edit), notes, owners/shares (owner only, shown only if co-owned).
2. **Papers:** list of documents with expiry status pills, `Add document` button.
3. **Costs** (owner only): list of cost entries with confidence icons, running total, `Add cost`. Footer: "Total cost ₦X (2 estimated)".
4. **Sale** (owner only): if unsold, `Record sale`. If sold, sale summary, payments, balance, profit with label.
5. **History:** audit trail of changes for this car (owner only).

### 4.8 Add / Edit Document
- Fields: Type (dropdown), Number (optional), Issue date (optional), **Expiry date (required)**, Photo/scan (camera or file).
- On save, show the countdown: "Expires in 45 days."
- If the type is not listed: `Add a new type` (owner only) with name and alert days.

### 4.9 Papers Dashboard
- Four tabs with counts: `Expired`, `7 days`, `30 days`, `All valid`.
- List: car, document type, expiry date, days left/overdue, `Mark renewed` (opens edit with new expiry).
- Sorted by soonest. Colour and word on each row (e.g. `EXPIRED 12 days ago`, `7 DAYS LEFT`).

### 4.10 Add Cost (quick-add)
- **Three fields on first view:** Car (search/select), Amount (₦), Category (chips: Purchase, Clearing, Transport, Repair, Paint, Tyres, Commission, Other).
- Below, collapsed: Confidence (default `Estimated`), Date (today), Vendor, Note, Receipt photo, `Split across several cars`.
- Button: `Save`. After saving: toast "Cost added" with `Add another` button.
- **Staff version:** same form, but the saved message reads "Sent to the owner for approval." Staff never see totals after saving.
- **Offline:** if no connection, "Saved on your phone. It will send when you are online." plus a `Waiting to sync (n)` badge.

**Confidence help text** (tap the `?`):
- Confirmed: "I have a receipt or proof."
- Estimated: "I think this is about right."
- Verbal: "Someone told me, no receipt."

### 4.11 Split a Bill
- Total amount, description, pick cars, split `Equally` or `Custom amounts`. Live check: "₦X of ₦Y assigned." Save disabled until it matches exactly.

### 4.12 Review (owner)
- **Pending costs** list: car, category, amount, who submitted, date, receipt thumbnail. Actions: `Approve`, `Edit`, `Reject` (reason optional). `Approve all` for routine items with a confirmation.
- **Alerts** tab: expiry alerts and aging alerts, each with `Done`.
- **Empty state:** "Nothing to review. Good."

### 4.13 Record Sale (owner)
Stepper with 4 steps:
1. **Buyer:** name, phone (optional ID photo with consent line).
2. **Price and payment:** sale price, deposit paid now (amount, cash/transfer), broker (optional), date.
3. **Trade-in (optional):** `Buyer is trading in a car` shows trade-in details (plate, make, model, year) and agreed value. Shows live: "Buyer still owes ₦X after trade-in."
4. **Cost checklist (required):** for each of Clearing, Repairs, Paint, Tyres, Transport, Commission, choose `Cost added` or `None`. Cannot finish until all six are answered. Any `None` on a car with no costs in that category is accepted but recorded.

**Result screen:** sale summary, balance owed, **profit with label**, `Print receipt` (template, labelled as such), `Add payment`.

### 4.14 Sale Detail and Payments
- Payments list, balance, `Add payment` (amount, method, date, reference). When balance reaches zero, status becomes `Paid` and the car becomes `Sold`.

### 4.15 Sales List (owner)
- Month filter, list of sales with buyer, car, price, balance, profit with label. Totals row at top with the incomplete-sales count.

### 4.16 Cash Count (blind)
1. Staff/owner enters the counted cash, a note, and taps `Submit count`.
2. Only then does the screen reveal Expected (owner view) and Variance. Staff see only "Count submitted."
3. Owner sees variance in red if not zero and taps `Sign off` to lock the day.
- Owner can tap `Ask for a recount`, which notifies the counter.

### 4.17 Overhead (owner)
- Month picker, list of items (rent, security, generator fuel, wages, other), amount each. Footer shows total and `Cost per car per day (estimated)`.
- Toggle on Sales and Cars: `Before overhead` / `After holding cost`.

### 4.18 Staff Management (owner)
- List staff, `Add staff` (name, phone/email, temporary password), `Deactivate`. Short note: "Staff cannot see costs, prices paid, or profit."

### 4.19 Settings (owner)
- Business name, reminder settings (email, days before: 30 and 7, editable per document type), document types, PIN lock, timezone (default Lagos).

### 4.20 Import from Excel (owner)
1. `Download template` button.
2. Upload file.
3. **Preview screen:** counts ("48 cars OK, 2 need fixing"), table of problem rows with plain reasons.
4. `Fix and re-upload` or `Import the 48 good rows`.
5. Done screen: "48 cars added."

### 4.21 Export and Delete (owner)
- **Export all my data:** produces an Excel plus a photo ZIP, emailed as a download link valid 24 hours.
- **Delete my account:** type the business name to confirm. Explain: "Your data is removed after 14 days. You can cancel until then."

### 4.22 Help
- Short guides (add a car, add a cost, understand confidence labels, how reminders work), and a `Contact support` button (WhatsApp link and email).

---

## 5. User Stories and Acceptance Criteria

Format: **As a** [role], **I want** [goal] **so that** [benefit]. Each has testable criteria.

### Papers (Phase 1)

**US-1:** As an owner, I want to be reminded before a car's paper expires so that I never get caught with an expired document.
- Email sent at 30 days and 7 days before expiry, exactly once each.
- Email lists car, plate, document, expiry date, days left.
- If the system was down at send time, the reminder is sent when it recovers.
- Renewing the document (new expiry) resets future reminders.

**US-2:** As staff, I want to add a document with a photo so that proof is stored with the car.
- Camera or gallery upload works on Android and iPhone browsers.
- Image is resized, stored, and viewable on the Papers tab.

**US-3:** As an owner, I want to import my existing car list so that I don't retype it.
- Valid rows import; invalid rows are listed with row number and reason; nothing is imported silently or partially without confirmation.

### Costs and profit (Phase 2)

**US-4:** As an owner, I want to log a cost in under 30 seconds so that I actually do it.
- Three fields on the first screen; save in one tap.

**US-5:** As an owner, I want to see how reliable each profit figure is so that I do not trust incomplete numbers.
- Every profit displays `Complete`, `Incomplete (n estimated)` or `Unverified` according to the rules in `BUILD_PLAN.md` section 6.

**US-6:** As an owner, I want to be forced to confirm common costs at sale time so that forgotten costs are caught.
- Sale cannot be completed until all six checklist items are answered.

**US-7:** As an owner, I want to see how long each car has sat so that I can act on dead stock.
- `Day X on stand` on every unsold car; cars over 30/60/90 days are flagged.

### Real deals (Phase 3)

**US-8:** As an owner, I want to accept a trade-in so that swaps are recorded properly.
- A new stock car is created at the agreed value; the sale balance reflects the trade-in.

**US-9:** As an owner, I want to split profit on co-owned cars so that partners are paid correctly.
- Shares must total 100%; profit splits to the kobo with the remainder to the largest share.

**US-10:** As an owner, I want holding costs shown so that I see true profit.
- Toggle between before and after overhead; stored costs never change.

### Control (Phase 4)

**US-11:** As an owner, I want staff to be unable to see costs or profit so that my numbers stay private.
- No cost, price paid, profit or total field in any staff page, API response, export or error message.

**US-12:** As an owner, I want to approve staff-entered costs so that nothing is added without my knowledge.
- Staff costs appear as Pending, excluded from totals until approved.

**US-13:** As an owner, I want counted cash recorded before the expected figure is shown so that variance is honest.
- Expected value is not sent to the staff client before submission.

### Trust (Phase 5)

**US-14:** As an owner, I want to export or delete all my data so that I stay in control.
- Export delivers everything entered; deletion removes data after the grace period and sends a confirmation.

---

## 6. Excel Import Template

**Sheet name:** `Cars`. Row 1 = headers (exact text). Row 2 is an example row that is ignored.

| Column | Header | Required | Format / allowed values |
|---|---|---|---|
| A | Plate Number | Yes | Text, unique per stand |
| B | Make | Yes | Text (e.g. Toyota) |
| C | Model | Yes | Text (e.g. Camry) |
| D | Year | Yes | 1980 to current year + 1 |
| E | Status | No | Incoming / Reconditioning / Ready / Reserved / Sold (default Incoming) |
| F | VIN | No | 17 characters if provided |
| G | Colour | No | Text |
| H | Mileage (km) | No | Whole number |
| I | Source | No | Tokunbo / Nigerian-used / Consigned / Trade-in |
| J | Date Acquired | No | DD/MM/YYYY (default today) |
| K | Asking Price (₦) | No | Number, no symbols |
| L | Insurance Expiry | No | DD/MM/YYYY |
| M | Roadworthiness Expiry | No | DD/MM/YYYY |
| N | Hackney Permit Expiry | No | DD/MM/YYYY |
| O | Vehicle License Expiry | No | DD/MM/YYYY |
| P | Purchase Cost (₦) | No | Number; imported as a `Purchase` cost with confidence `Estimated` (owner imports only) |

**Row error messages (plain language)**
- "Row 7: Plate number is missing."
- "Row 12: Year '2035' is not valid."
- "Row 15: Date '31/02/2024' is not a real date. Use DD/MM/YYYY."
- "Row 20: Plate 'ABC123XY' appears twice in this file (rows 20 and 31)."
- "Row 24: Plate 'LSR456AA' is already in your stand."

---

## 7. Message and Notification Copy

**Expiry email: 30 days**
> Subject: Paper due soon: {Make} {Model} ({Plate})
> Hello {Name}, the {DocumentType} for {Make} {Model} ({Plate}) expires on {Date}, in {N} days. Open StandBook to update it once renewed.

**Expiry email: 7 days**
> Subject: URGENT: {DocumentType} expires in {N} days, {Plate}
> {Make} {Model} ({Plate}): {DocumentType} expires on {Date}. Renew it now to avoid fines or a blocked sale.

**Expired**
> Subject: EXPIRED: {DocumentType} for {Plate}
> This document expired on {Date}. Do not drive or sell this car until it is renewed.

**Aging alert**
> {Make} {Model} ({Plate}) has been on your stand for {N} days.

**Pending cost (to owner, daily digest)**
> You have {N} costs waiting for approval.

**Empty state / toast lines**
- "Saved."
- "Sent to the owner for approval."
- "Saved on your phone. It will send when you are online."
- "Something went wrong. Your entry is safe. Try again."

**Error tone:** say what happened, then what to do. Never blame the user, never show technical codes.

---

## 8. Privacy Promise (shown on sign-up and in Settings)

> **Your numbers are yours.**
> - Only you, the owner, can see what you paid, what you charged, and your profit.
> - Staff can add cars and papers, but never see your costs or profit.
> - We never share your data and never sell it.
> - You can download everything or delete everything at any time.
> - Your data is stored securely and backed up daily.

(Final legal wording to be supplied by a Nigerian lawyer. See `LAUNCH_AND_OPERATIONS.md`.)

---

## 9. Receipt Template (labelled "Template")

Fields: business name, date, receipt number, buyer name, car (make, model, year, plate, VIN), amount paid now, payment method, balance remaining, signature lines for seller and buyer. Footer: "This receipt is a template. Review with your lawyer before relying on it."

---

## 10. Document Type Defaults

| Document | Alert days | Notes |
|---|---|---|
| Insurance | 30, 7 | |
| Roadworthiness | 30, 7 | |
| Vehicle License | 30, 7 | |
| Hackney Permit | 30, 7 | Rules vary by state; editable |
| Proof of Ownership | none | No expiry by default; optional date |
| Customs Papers | none | No expiry by default; optional date |

Owners can edit alert days per type and add custom types. Do not hard-code state-specific rules.

---

## 11. Status Definitions

**Car status:** `Incoming` (bought, not yet on stand), `Reconditioning` (being repaired/cleaned), `Ready` (for sale), `Reserved` (deposit taken), `Sold`.

**Document status:** `Valid` (more than 30 days), `Due soon` (8-30), `Critical` (0-7), `Expired` (past).

**Cost confidence:** `Confirmed`, `Estimated`, `Verbal`.

**Profit label:** `Complete`, `Incomplete (n estimated)`, `Unverified`.

**Sale status:** `Deposit`, `Part-paid`, `Paid`.

---

## 12. Visual Style

- **Colours:** Primary deep green `#0F5132`, accent amber `#F59E0B`, danger red `#B42318`, success green `#16A34A`, neutral greys, white background.
- **Type:** system font stack, 16px minimum body text, 44px minimum tap targets.
- **Components:** rounded cards, large primary buttons at the bottom of forms, bottom sheet for the `Add` menu, toast confirmations.
- **Icons:** simple outline icons with text labels.
- **Dark mode:** optional later, not in v1.

---

## 13. Accessibility and Language

- Contrast ratio of at least 4.5:1 for text.
- Status always shown with a word and an icon as well as colour.
- All form fields have visible labels and error text beside the field.
- English only in v1. Keep copy simple enough to translate later (no concatenated sentences, copy kept in one `strings` module).

---

## 14. Out of Scope for v1

Share card, WhatsApp/SMS sending, consignment payouts, PDF agreements, handover checklist, OCR, multi-stand, native apps, dark mode, languages other than English.

---

## 15. Prompt for Claude

```
Read PRODUCT_SPEC.md and BUILD_PLAN.md. For the task I give you, implement the
screens exactly as specified here (fields, labels, empty states, error copy).
If something is missing from the spec, list your questions before coding. After
building, walk through each acceptance criterion for the relevant user story and
report PASS or FAIL with evidence.
```
