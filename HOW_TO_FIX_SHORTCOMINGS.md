# How to Fix the Shortcomings (Dealer Edition)

> Working name: **StandBook** (placeholder). This document lists every weakness found in the dealer-only product idea and the specific fix for each one.

**Core principle:** shrink the product, make every number honest about its own reliability, and prove demand before building.

---

## Summary Table

| # | Shortcoming | Fix | Phase it lands in |
|---|---|---|---|
| 1 | Dealers don't want sensitive numbers recorded or stored by strangers | Owner-only privacy design, export/delete anytime, encryption, trust-first entry product | Phase 0-1 |
| 2 | Profit is only as good as the costs entered (false confidence) | Cost confidence labels, sale-time checklist, overhead allocation, shared-bill splitting | Phase 1 |
| 3 | Real deal types missing (swaps, co-owned stock, brokers) | Model them in the data model from day one | Phase 1-2 |
| 4 | Staff must enter costs but shouldn't see profit | Submit-only staff, owner approval, blind cash count | Phase 2 |
| 5 | MVP too big | One wedge only | Phase 1 |
| 6 | Original hook (document expiry) was thrown away | Bring it back as the free/cheap entry product | Phase 0-1 |
| 7 | Market and pricing are guesses | Test small vs. mid stands, sell via trusted networks, price by real payment | Phase 0 |
| 8 | Economics and operations don't scale | Photo limits, cheap hosting, offline-tolerant entry, self-serve onboarding | Phase 1-3 |
| 9 | Legal and trust gaps | Data minimisation, NDPA 2023 policy, lawyer-vetted templates | Before first paying customer |
| 10 | Weak validation bar | Hard, measurable pass/fail tests | Phase 0 |

---

## Fix 1: Privacy and Trust (the central barrier)

**Problem:** Many dealers under-record prices, pay cash, and keep margins private. A system that stores cost, price and profit can feel like a liability, especially in the cloud.

**Fixes**
- **Owner-only by design.** Costs, sale prices and profit are visible only to the owner account. No partner, staff or "tax-style" report views in v1.
- **Plain-language promise on the first screen:** who can see what, where data is stored, and that data is never shared.
- **Export and delete anytime.** One tap to download everything, one tap to erase it.
- **Encrypt at rest**, and add an app PIN or biometric lock on phones.
- **The owner decides what to record.** Cost and profit tracking is his *private ledger*, separate from receipts he issues to buyers. Never force a sale price to match a legal figure.
- **Fallback:** if trust remains the blocker in interviews, build a local-first version (data on the phone with encrypted backup) instead of a pure cloud product.

**Success test:** In interviews, at least 6 of 10 dealers say they would store costs in the app after reading the privacy promise.

---

## Fix 2: Garbage In, Confident Garbage Out

**Problem:** If a dealer forgets two repair entries, the app shows an inflated profit with no warning.

**Fixes**
- **Cost status on every entry:** `Confirmed`, `Estimated`, or `Verbal / no receipt`.
- **Profit shows a confidence label:** "Profit ₦X (incomplete: 2 estimated costs)" rather than a single clean number.
- **Sale-time checklist** before closing a sale: "Clearing? Repairs? Paint? Tyres? Transport? Commission?" with an explicit **"None"** answer for each. This catches forgotten costs at the moment it matters.
- **Overhead allocation.** The owner enters monthly stand costs (rent, security, generator, wages). The system spreads them across cars per day on stand, to show **profit after holding cost**.
- **Split shared bills.** One clearing invoice can be divided across several cars.
- **Record the exchange rate** at payment time for imported cars, so the naira cost is fixed historically.
- **Fast entry.** A 3-field quick-add (car, amount, category), with optional receipt photo or voice note. Target: under 30 seconds per entry.

**Success test:** A dealer can add a cost in under 30 seconds, and every profit figure displays its completeness status.

---

## Fix 3: Model How Dealers Actually Trade

Build these into the sales model from day one:

- **Part-exchange (swap).** A sale can include a trade-in line, which creates a new vehicle in stock at a negotiated value.
- **Co-owned stock.** Each car has owner shares (e.g. 60/40), and profit splits automatically.
- **Brokers on either side.** Commission per party, tracked as a cost.
- **Quick-flip flag** for cars bought and resold with no reconditioning, so they don't clutter reports.

**Success test:** A real swap deal from a dealer interview can be entered end to end without workarounds.

---

## Fix 4: The Permission Logic Hole

**Problem:** Staff need to enter costs but shouldn't see totals or profit. Hiding numbers also doesn't stop theft.

**Fixes**
- **Staff submit, owner approves.** Staff entries appear as "pending". The owner approves with one tap from a daily review list, with a small auto-approve limit for routine items.
- **Staff never see** purchase cost, running totals, sale profit or other cars' costs.
- **Blind cash count.** Staff enter the cash they counted *before* the system reveals the expected figure, so variance is hard to fake.
- **Owner spot checks.** Random "recount this" prompts.
- **Honest pitch:** the app *reduces* leakage and *exposes* it. It cannot stop theft.

**Success test:** A staff account cannot reach any cost, profit or total through the UI or the API (verified by automated tests).

---

## Fix 5: Shrink the MVP to One Wedge

**Recommended wedge:** *"Every car's cost and profit, with honest completeness."*

MVP contains only:
1. Inventory (with Excel import)
2. Quick cost entry per car
3. Sale record with deposit and balance
4. Profit with confidence label, plus days-on-stand

**Deferred until paying users ask:** cash book, share card, handover checklist, consignment, commissions, PDF agreements.

**Alternative wedge:** if interviews show money disappearing from the stand matters more than profit visibility, choose **cash book + balances owed** instead. Pick one, never both.

---

## Fix 6: Bring Back the Hook (Document Expiry)

- Launch a **free or cheap "papers tracker"** first: reminders for insurance, roadworthiness, customs and proof of ownership.
- It carries no sensitive money data, so it is low-risk for the dealer.
- It builds the daily habit and trust.
- **Upsell the cost and profit ledger** to dealers who stay.

This also solves the privacy barrier: trust is earned *before* sensitive numbers are requested.

---

## Fix 7: Market and Pricing

- **Test small stands (10-30 cars) separately** from mid stands (30-150) before assuming a sweet spot.
- **Sell through trusted networks:** market associations, popular dealers' referrals, clearing agents and mechanics.
- **Use the share card as marketing** (later phase), with a small watermark on every image a dealer sends.
- **Price options to test:** annual prepay with discount, or one-time setup plus low annual fee.
- **Collect via** Paystack or Flutterwave, or bank transfer with a manual receipt at first.
- **Do not build billing** until someone has paid you manually.

---

## Fix 8: Economics and Operations

- **Resize photos on upload** and cap them (e.g. 6 per car) to control storage cost.
- **Cheap hosting, low fixed costs.** Watch dollar-priced services and review pricing against exchange rates quarterly.
- **Tolerate bad connections.** Quick-entry forms queue offline and sync when data returns. Do not promise full offline access.
- **Scale onboarding.** Provide a validated Excel template dealers fill themselves, charge a modest setup fee for hands-on import, and train one dealer-side "champion" per stand.

---

## Fix 9: Legal and Trust

- **Collect the minimum.** Buyer ID capture is optional.
- **Privacy policy and consent text** aligned with Nigeria's Data Protection Act 2023 (NDPA), reviewed by a Nigerian lawyer.
- **Lawyer-vetted receipt and agreement templates.** Label them "templates" until reviewed.
- **Frame installment tracking as a record**, not a legal instrument.
- **Breach plan:** encrypted ID images, access logs, and a basic response procedure.

---

## Fix 10: Validation and Planning

Replace "1 of 3 dealers says they'd pay" with hard evidence:

| Test | Passing bar |
|---|---|
| Interviews | 10 dealers; at least 6 describe a specific recent money or paperwork loss |
| Sheets prototype | 3 dealers enter costs on their own for 2 weeks without being chased |
| Willingness to pay | 2 dealers **actually pay** (even a small amount) for the pilot |
| Retention | Still using it in week 4 |

**Kill rule:** if dealers will not voluntarily enter costs, stop and rethink the premise. That failure saves months of building.

---

## Recommended Order of Work

1. Interview 10 dealers (answers fixes 1, 4 and 7).
2. Build the **Google Sheets prototype**: cost, profit and completeness wedge, plus an expiry tracker (fixes 2, 5 and 6).
3. Test voluntary use and take **real payment** for the pilot (fix 10).
4. Build the hosted MVP with part-exchange, owner approvals and offline-tolerant entry (fixes 3, 4 and 8).
5. Complete legal review and the privacy statement before the first paying customer (fix 9).

---

## Dealer Interview Questions

1. How do you track what each car cost you today?
2. When did you last sell a car and not know your real profit?
3. How many cars have been on your stand over 3 months, and roughly how much money is stuck?
4. Who handles cash on the stand, and has money gone missing?
5. Do you sell on installments? How do you track balances?
6. Do you do swaps or part-exchange? How often?
7. Would you be comfortable storing your costs in an app? What would make you comfortable?
8. What would you pay monthly to know all this without asking your staff?
