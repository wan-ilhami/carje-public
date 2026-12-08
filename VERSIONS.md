# Versions

| Package  | Version | Updated    |
|----------|---------|------------|
| frontend | 0.1.0   | 2026-12-08 |
| backend  | 0.0.1   | 2026-12-08 |

Hosted as two Vercel projects (frontend and backend) with Neon Postgres.

## Changes

### 2026-12-08
- New design-system pass: skip link, field-level form errors, loading skeletons on every workshop page, toasts,
  grouped sidebar, breadcrumbs, a light/dark theme toggle, accessible confirm and prompt dialogs, unsaved-changes guard.
- Printable vehicle history; invoice pages link back to their job.
- Operational metrics endpoint for monitoring.

### 2026-12-04
- Sessions list, sign out everywhere, idle timeout.
- Customers can cancel or reschedule a booking from a link; unverified booking requests hold no slot.
- Courtesy-car loans flag when overdue; a car cannot be lent twice at once.
- 375 px phone pass: signature pad, walkaround pins and wear grid are touch-friendly; dates read as people write them.
- Failed reminder mails are retried on the next run.

### 2026-12-01 to 2026-12-05
- Accessibility fixes (contrast, ARIA roles, page titles) checked by automated scans.
- Reproducible builds.

### 2026-11-30
- One place each for invoice settlement, line money and the stock policy.

### 2026-11-24
- Personal garage: fuel log, road tax and insurance expiry, service due, and a calendar feed for a phone calendar.
- Odometer photo read at job intake, on the device only.
- Service rules seeded from typical make and model intervals.
- Stricter security headers and cross-site request protection; readiness check.

### 2026-11-15
- Vehicle checkup: next-service prediction, advisor, parts suggestions, digital service passport in the portal.
- Vehicle intake walkaround with damage map.

### 2026-11-11
- Digital signatures, tyre and brake wear view, diagnostic codes, courtesy cars, e-invoice support.
- English-only interface.

### 2026-11-07
- First version: cars, customers, jobs, stock, service due, reminders, invoices, customer portal.
