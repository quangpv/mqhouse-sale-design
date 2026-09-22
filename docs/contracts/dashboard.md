# Dashboard (Overview / Analytics)

The home overview screen showing counts, charts, and — for administrators — revenue insight.

_Source: Spec.md lines 10-13, permission `xem_dashboard`._

## Purpose
The dashboard gives an instant picture of the business: how many properties and rooms exist, their approval state, room occupancy, and (for top administrators) revenue.

## Key concepts
- Counts, pie charts, and bar charts.
- Room occupancy split: vacant rooms vs. rented rooms.
- Revenue reporting (top-level only).

## Rules

### What everyone sees
- Total **number of properties** and **number of rooms**.
- How many properties are **approved** and how many are still **pending**.
- A **pie chart** and a **bar chart** for the overall picture.

### Room chart
- Shows how many rooms are **vacant** vs. how many are **rented**.

### Revenue (top-level only)
- Only **Admin / Super Admin** (`xem_dashboard`/revenue) also see:
  - This month's earnings.
  - Which properties are performing best ("chạy tốt").

### Scoping
- An **Area Manager** sees the dashboard **scoped to their managed regions** (implied by the region-scoping principle, R2 in README).
- A **Householder** sees their own portfolio overview.
- Unauthenticated users are not shown the dashboard.

## Permissions summary

| Action/view | Guest | Sale | Householder | Manager | Admin | Super Admin |
|---|---|---|---|---|---|---|
| Overview counts & charts | – | – | ✔ (own) | ✔ (region) | ✔ | ✔ |
| Revenue & best performers | – | – | – | – | ✔ | ✔ |