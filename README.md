# carje

**A workshop system for car garages.**

carje tracks every car a workshop services, every spare part changed, the parts stock, the money, and when each car's
next service is due. Staff work from a phone or a desk; customers get a portal with their own car history and email
reminders. One installation serves many workshops, each fully isolated from the others. A personal garage view covers
the owner's own cars (fuel log, road tax, insurance, service due).

For: independent car workshops and their customers, and anyone who keeps their own cars in order.

## Screenshots

| | |
|---|---|
| ![Dashboard](assets/screenshots/dashboard.png) | ![Jobs list](assets/screenshots/jobs.png) |
| Dashboard: open jobs, due cars, low stock | Jobs list with filters and saved views |
| ![Job detail](assets/screenshots/job-detail.png) | ![Job board](assets/screenshots/job-board.png) |
| A job: parts, labour, barcode scan, close | Job board from waiting to collected |
| ![Parts](assets/screenshots/parts.png) | ![Invoices](assets/screenshots/invoices.png) |
| Parts catalogue with stock on hand | Invoices with status and balance |

![Reports](assets/screenshots/reports.png)

Reports: revenue, top parts by margin, mechanic workload, stock value. All screenshots show sample demo data.

## Features

**Cars and customers**
- Customer and car records (plate, mileage, history); search across everything and a command palette.
- Digital service passport and a printable, PDF vehicle history.
- Vehicle checkup that predicts the next service and suggests parts.
- Vehicle document vault (registration, insurance, and similar files) per car.
- Service wear tracking (tyres, brakes) and diagnostic trouble code notes per job.
- Customer import and export, saved filters on every list.

**Jobs and workshop floor**
- Open, work and close service jobs with parts and labour lines; barcode scan or camera scan to add parts.
- Job board (waiting, in bay, waiting parts, ready, collected) and bay planning.
- Walkaround inspection with pinned damage marks, odometer photo read by on-device OCR, and customer signatures.
- Job photos, job timers, checklists, and warranty tracking on parts and labour.
- Mechanics see parts and quantities, never prices.
- Courtesy cars with loans and an overdue flag.

**Stock and buying**
- Append-only stock ledger: receive, adjust, transfer between branches; no move can take more than is on hand.
- Low-stock and reorder lists, part labels, suppliers, purchase orders, supplier returns.
- Multiple branches with their own stock.

**Next service due and reminders**
- Per-workshop service rules by distance, months or both, and service-interval templates.
- Due list (ok, soon, overdue, unknown) with email reminders that never repeat within 30 days.
- Renewals (road tax, insurance), win-back messages for lapsed customers, seasonal campaigns, referrals.
- Message templates and a message log; push notifications for staff.

**Money**
- Estimates and quotes the customer approves online; invoices from done jobs; payments, deposits, credit notes, refunds.
- Online payment links, discounts, service packages and prepaid plans.
- Per-workshop tax settings; amounts are whole sen, never floats.
- Cash-up, expenses, commission, a simple ledger and accounting export.
- Malaysian e-invoice (MyInvois) submission support.
- Reports with CSV export, scheduled report emails, owner summary, customer feedback and claims.

**Customer side**
- Portal: car history, due dates, invoices, quotes, estimates, bookings, a self-service mileage update, document upload.
- Online booking with email verification, and a link to cancel or reschedule.
- Tokenised public pages for quotes, estimates, deposits, payments and feedback; no account needed.

**Personal garage**
- Fuel log with tank-to-tank economy, road tax and insurance expiry, worst service-due per car.
- A calendar feed (ICS) that a phone calendar can subscribe to.

**Platform and security**
- Roles: owner, admin, mechanic, customer. Row-level security keeps each workshop's data apart.
- Single sign-on, optional two-factor with step-up for sensitive actions, session list and sign out everywhere.
- API tokens with scopes, outgoing webhooks, an OpenAPI description of the API.
- Audit log, backups with restore checks, health and status endpoints, metrics, privacy exports and anonymisation.
- Offline-friendly pages: actions made without a connection are replayed when it returns.

## Tech stack

Next.js and React (frontend), NestJS (backend), Postgres with Drizzle, Redis (optional, rate limits), S3-compatible
photo storage, Playwright and Vitest for tests. See [ARCHITECTURE.md](ARCHITECTURE.md).

## How it is built

A Next.js frontend talks to one origin; it forwards `/api/v1/*` to a NestJS backend organised as one module per
feature. Every tenant table is protected twice: by the repository layer and by Postgres row-level security. Money is
integers, stock is a ledger, and risky writes take an idempotency key.

## About this repository

This is the public showcase of carje. The application code lives in a private repository. This repo holds only the
product description, the architecture overview, the version history and screenshots. It contains no source code,
keys, tokens, internal URLs or personal data.
