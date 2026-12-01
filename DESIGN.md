# DESIGN.md: contract for the agent

A model fills every gap in a brief with the most common choice; this contract removes the gaps.

How it came to be: during the iterations, each rejection was stored as a rule on the design canvas (design tokens, components and a decision log that the agent read on every call). After the final design was approved, the agent consolidated those rules into this one file, so the next screen can start from it instead of from a blank prompt.

## 1. Product and user

- Product: Kasflow, payments for small Indonesian merchants (QRIS, virtual accounts, e-wallets, cards).
- User of this screen: the owner, opening the app in the morning.
- The screen answers two questions, in this order: **What happened?** and **What do I need to do?** Anything that answers neither does not ship.

## 2. Layout

- Sidebar on the left, sitting on the ground colour (no card around it). Collapsible to a 56 px icon rail.
- Main sheet on the right. Top: greeting, date, settlement cutoff; one primary action ("Create payment").
- Hero band: *Collected today* (with comparison to the same hour last week) and *Available to pay out* (with the upcoming payouts per bank). This is the only brand-coloured surface in the main sheet.
- Metric strip: four metrics in one row, separated by hairlines, no boxes, no icons.
- Lower area: left = daily volume chart + recent payments; right = *Needs attention*, sorted by deadline.

## 3. Navigation (by merchant jobs)

```
Home
Get paid      → Payments · Invoices & links · Customers
Manage money  → Balance & payouts · Disputes (count) · Reports
—
Developers · Settings · signed-in user
```

- No "Dashboard" item (Home is the dashboard), no "Profile" item (the user card opens it), no "Create" items (creating is an action on the page).
- Scope of this example: only Home is designed. The other items are shown so the navigation reflects the whole product, but their pages are out of scope.
- A count badge is allowed only where the number needs action (Disputes). No "New", "Pro" or "Beta" badges.

## 4. Colour

| Role | Token | Rule |
|---|---|---|
| Ground | `--color-b2-ground` | Cool blue-grey app background. |
| Card | `--color-b2-card` | White content sheet. |
| Ink / muted | `--color-b2-ink`, `--color-b2-muted` | Text only. |
| Brand | `--color-b2-brand` | The one brand colour. Used as **surfaces** in at most four places: hero band, active nav item, chart highlight, primary button. |
| Status | `--color-b2-success`, `--color-b2-danger`, `--color-b2-warn` | Status meaning only: dots, deltas, deadlines. Never decoration. |

Banned: gradients as decoration, glow, glassmorphism, more than one accent, neon on dark.

## 5. Type

- Headings and numbers: Manrope 700–800 with tabular digits (`font-variant-numeric: tabular-nums`), so amounts line up in columns.
- Body and labels: Geist 400–500.
- Scale locked to five tokens: 12 / 14 / 16 / 24 / 40 px. No other sizes.

## 6. Numbers and charts

- Every delta names its comparison ("+7.2% vs October", "−0.8 pt VA timeouts on Nov 20"). A delta that cannot say what it compares to is removed.
- A bad change is red even when the number goes up; a good change is green even when it goes down (refunds −12% is green).
- Charts have a value axis, a unit in the subtitle, and annotate the one or two points that explain the period (the peak day, a bank outage).

## 7. Lists and actions

- *Needs attention* is a plain list separated by hairlines: title + amount, cause, deadline, one real button. Only the most urgent item gets the primary button and a red deadline.
- Tables: status as a dot + text, amounts right-aligned, order ID in muted text.

## 8. AI assistant

- Closed: a tab on the right screen edge ("Ask kasflow"). Open: a 460 px panel.
- Every answer is grounded: it cites the data set, the filter (with "Show query") and any external log it used.
- It may suggest one next step; nothing is sent until the user approves.
- It states its limits on screen: read-only, cannot move money or change settings, can be wrong.
- Banned: sparkle icons, "AI Powered" / "Beta" badges, generic advice ("leverage this momentum").

## 9. Language and data

- English only in the UI. No mixed Indonesian/English.
- Realistic, internally consistent example data: the success-rate drop in the metric strip, the outage on the chart and the AI answer refer to the same event.

## 10. Review gate

No screen is accepted until it passes [`CHECKLIST.md`](CHECKLIST.md) on a rendered screenshot, not on the code.
