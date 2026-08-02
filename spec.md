# spec.md — Rosie's Dog Walking Quote Calculator

## Goal
A single self-contained HTML page that instantly calculates walk prices for Rosie and her customers. No backend, no dependencies, works offline. Rosie edits pricing by changing numbers in the HTML file.

## User Scenarios

**Scenario A — Customer self-service**
- Visitor opens the page on phone or desktop.
- Enters: number of dogs (1–5), date (native picker, min=today).
- Sees: line-item breakdown and total instantly.
- Changes any input; total updates in <100 ms.
- No login, no save, no cookies.

**Scenario B — Rosie quoting over text**
- Rosie opens the same page on her phone.
- Taps inputs to match the customer's request.
- Reads total and breakdown to the customer.
- Closes page; no data persists.

## Functional Requirements

| ID | Requirement | Visible failure if ignored |
|----|-------------|----------------------------|
| FR1 | Input: number of dogs (integer 1–5, default 1, hard max 5) | Total wrong for multi-dog walks |
| FR2 | Input: date picker (native `<input type="date">`, `min=today`) | Past dates selectable or future dates blocked |
| FR3 | Same-day surcharge: auto-detected — if selected date = today **in Rosie's timezone (Europe/London)** AND current time in that timezone ∈ [09:00, 16:00) | Surcharge applies at wrong times/dates |
| FR4 | Base rate: `BASE_RATE_CENTS = 2500` (editable constant, $25.00) | All prices wrong |
| FR5 | Multi-dog discount: each additional dog beyond 1st = 50% off base rate (3 dogs = 1×base + 2×0.5×base = 2×base) | 3-dog price ≠ 2×base |
| FR6 | Same-day surcharge: `SAME_DAY_SURCHARGE_CENTS = 1000` (editable constant, $10.00) added **after** holiday multiplier | Same-day price = advance price on holiday |
| FR7 | Holiday multiplier: `HOLIDAY_MULTIPLIER = 2` (editable constant) applied to **subtotal before surcharges** (base + multi-dog) | Holiday price = regular price |
| FR8 | Holidays: `HOLIDAY_MONTH_DAYS = [[12,24],[12,25],[12,31],[1,1],[7,4]]` — evaluated for the **selected date's year** | Christmas 2027 not recognized |
| FR9 | No stacking discounts: only multi-dog discount applies; surcharges always apply on top | Double-discounted total |
| FR10 | Output: line items in order — Base, Multi-dog discount (if >0), Same-day surcharge (if applies), Holiday multiplier (if applies), **Total** — only non-zero rows shown | User can't verify calculation |
| FR11 | All currency formatted as `$XX.00` (two decimals, USD) | Shows `25` instead of `$25.00` |
| FR12 | Recalculation on every input change, no button needed | User must click "Calculate" |
| FR13 | Page loads and is interactive in <200 ms on 3G mobile | Spinner or blank screen |
| FR14 | Works offline after first load (no network requests) | Fails in airplane mode |
| FR15 | Rosie edits all pricing via clearly marked `const` at top of `<script>` | Pricing changes require code edits beyond constants |
| FR16 | Header: "Rosie's Dog Walking" | Missing business identity |

## Edge Cases & Rules

| Case | Rule |
|------|------|
| 1 dog, advance, non-holiday | Base only |
| 2 dogs, advance, non-holiday | Base + 0.5×Base |
| 3 dogs, advance, non-holiday | Base + 0.5×Base + 0.5×Base |
| Any dogs, same-day, non-holiday | Subtotal + $10 |
| Any dogs, advance, holiday | Subtotal × 2 |
| Any dogs, same-day, holiday | (Subtotal × 2) + $10 |
| Holiday on same day | Multiplier first, then surcharge |
| Dog count <1 or >5 | Clamp to 1–5; show clamped value |
| Selected date < today (Rosie's timezone) | Impossible (min=today) |
| Same-day check: date = today in **Europe/London** | Uses `Intl.DateTimeFormat` with `timeZone: "Europe/London"` |
| Same-day check: time ∈ [09:00, 16:00) in **Europe/London** | 09:00 inclusive, 16:00 exclusive |
| Rounding | All math in integer cents; divide by 100 only for display |
| Holiday list empty | No holiday multiplier ever |

## Out of Scope

- User accounts, login, history, saved quotes
- Payment processing, booking confirmation, calendar integration
- Recurring walks, packages, subscriptions
- Multiple walk durations (only 30-min base)
- Admin dashboard, analytics, A/B testing
- i18n, multi-currency, accessibility beyond native HTML semantics
- Service Worker (page must work without it)
- Automated tests, CI/CD, linting configs

## Acceptance Criteria

| AC | Pass condition |
|----|----------------|
| AC1 | Open file in Chrome/Firefox/Safari on desktop & mobile; calculator works identically |
| AC2 | Change any input; total updates instantly without page reload |
| AC3 | 1 dog, advance, non-holiday → `$25.00` |
| AC4 | 2 dogs, advance, non-holiday → `$37.50` |
| AC5 | 3 dogs, advance, non-holiday → `$50.00` |
| AC6 | 1 dog, same-day (9am–4pm London), non-holiday → `$35.00` |
| AC7 | 1 dog, advance, holiday (e.g., Dec 25) → `$50.00` |
| AC8 | 2 dogs, same-day, holiday → `$85.00` ((25+12.5)×2 + 10) |
| AC9 | Edit `BASE_RATE_CENTS = 3000`; 1 dog advance → `$30.00` |
| AC10 | Edit `SAME_DAY_SURCHARGE_CENTS = 1500`; 1 dog same-day → `$40.00` |
| AC11 | Edit `HOLIDAY_MULTIPLIER = 1.5`; 1 dog holiday → `$37.50` |
| AC12 | Holiday Dec 25 2027 triggers multiplier (month/day array) |
| AC13 | Disconnect network; reload page; calculator still works |
| AC14 | View source: all pricing constants at top of script, clearly labeled |
| AC15 | No external requests (Network tab empty after load) |
| AC16 | Header reads "Rosie's Dog Walking" |