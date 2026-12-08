# Megamp Internship Task — Battery Warranty Claims Dashboard

A self-contained warranty claims operations dashboard and one-page backend architecture proposal for **Megamp**.

## Deliverables

| File | Description |
| --- | --- |
| [`index.html`](./index.html) | Single-file Battery Warranty Claims Dashboard (HTML, CSS, vanilla JS). Opens directly in any browser with 15 embedded sample claims, live KPI summary cards, search by claim number or serial, status filtering, sorting, and stage transitions (`New -> Inspection -> Approved / Rejected`). |
| [`proposal.pdf`](./proposal.pdf) | One-page backend architecture proposal covering hosting & PostgreSQL database choices, core data model (`claims`, `claim_events`, `users`), role-based access control (RBAC), and a `Browser -> API -> Database` request-flow diagram. |
| [`notes.txt`](./notes.txt) | Planned next-step enhancements and disclosure of AI tools used. |

## How to Run

1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — no server, build step, or internet connection required.
2. Use the search bar to filter by **Claim No.** (e.g., `WC-1001`) or **Serial Number** (e.g., `MB12-240518-0042`).
3. Click summary cards or status pills to filter by claim stage (`All`, `New`, `Inspection`, `Approved`, `Rejected`).
4. Click **Move to Inspection**, **Approve**, or **Reject** on a row to advance its stage; summary counts and table rows update immediately (with an **Undo** toast and **Reset Sample Data** button).
