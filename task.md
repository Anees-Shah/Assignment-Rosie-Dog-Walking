# task.md — Rosie's Dog Walking Quote Calculator

## Task List (ordered, checkable)

- [x] **T01** Create `index.html` skeleton (doctype, html, head, body) — *FR13, FR14*
- [x] **T02** Add embedded `<style>`: mobile-first CSS (header, form, output, line items, total prominence) — *FR11, FR13, FR16*
- [x] **T03** Add header: "Rosie's Dog Walking" — *FR16*
- [x] **T04** Build quote form: dog count `<input type="number" min="1" max="5" value="1">`, date `<input type="date" min="today">` — *FR1, FR2, FR12*
- [x] **T05** Add output container `<output id="breakdown">` for line items + total — *FR10, FR11*
- [x] **T06** Write constants block at top of `<script>` (BASE_RATE_CENTS, SAME_DAY_SURCHARGE_CENTS, HOLIDAY_MULTIPLIER, HOLIDAY_MONTH_DAYS, ROZIE_TIMEZONE, BIZ_START_HOUR, BIZ_END_HOUR, MAX_DOGS) — *FR4, FR6, FR7, FR8, FR15*
- [x] **T07** Implement `isHoliday(dateStr)` using HOLIDAY_MONTH_DAYS + selected date's year — *FR8*
- [x] **T08** Implement `isSameDayBusinessHours(dateStr)` using Intl.DateTimeFormat with Europe/London, checking date = today AND hour ∈ [9, 16) — *FR3*
- [x] **T09** Implement `calculate(dogs, dateStr)`: base → multi-dog → holiday multiplier → same-day surcharge (all integer cents) — *FR4, FR5, FR6, FR7, FR9*
- [x] **T10** Implement `formatCents(cents)` using Intl.NumberFormat USD — *FR11*
- [x] **T11** Implement `renderBreakdown(dogs, dateStr, totalCents)`: build line-item array, filter non-zero, inject into DOM — *FR10, FR14*
- [x] **T12** Wire `input` event on both fields → `recalculate()` → update breakdown — *FR12*
- [x] **T13** Initial `recalculate()` on DOMContentLoaded — *FR12*
- [x] **T14** Verify no external requests (Network tab empty) — *FR14, FR15*
- [x] **T15** Test all acceptance criteria (AC1–AC16) manually in Chrome/Firefox/Safari mobile & desktop — *All FRs*

## Tag Index

| Task | Functional Requirements |
|------|------------------------|
| T01 | FR13, FR14 |
| T02 | FR11, FR13, FR16 |
| T03 | FR16 |
| T04 | FR1, FR2, FR12 |
| T05 | FR10, FR11 |
| T06 | FR4, FR6, FR7, FR8, FR15 |
| T07 | FR8 |
| T08 | FR3 |
| T09 | FR4, FR5, FR6, FR7, FR9 |
| T10 | FR11 |
| T11 | FR10, FR14 |
| T12 | FR12 |
| T13 | FR12 |
| T14 | FR14, FR15 |
| T15 | All FRs |