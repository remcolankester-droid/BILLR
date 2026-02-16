# BILLR

BILLR is a mobile-first Progressive Web App (PWA) for professional time tracking, travel tracking, kilometer reimbursement, reporting, and invoicing.

It is designed as a lightweight but powerful business tool that enables accurate work registration, automatic totals, invoice generation, and secure multi-user management.

Built with:
- React (mobile-first UI)
- Supabase (Auth + PostgreSQL + Row Level Security + Storage)
- Supabase Edge Functions (server-side email sending)
- Progressive Web App (Manifest + Service Worker)

---

# 🚀 Overview

BILLR enables users to:

- Start and stop work timers
- Instantly switch between Work and Travel
- Track breaks
- Register kilometer reimbursements
- Work offline with automatic sync
- View detailed daily and weekly totals
- Export CSV reports
- Generate professional PDF invoices
- Send invoices via email
- Install the app on mobile as a PWA

---

# 🔐 Authentication & Roles

## Self Signup
Users can create an account with:
- Name
- Email
- Password

On signup:
- A Supabase Auth user is created
- A corresponding `profiles` row is automatically created
- Default role = `employee`

Accounts are persistent and never auto-deleted.

---

## Roles

### Employee
- Start/Stop timer
- Switch between Work and Travel
- Add KM entries
- View and edit own entries
- Cannot access admin screens

### Admin
- Full access to all users
- Manage clients and projects
- View reports
- Generate invoices
- Send invoices
- View audit log
- Edit company settings

---

# ⏱ Timer System (Work / Travel)

## One Active Timer Per User

Each user may only have one running timer.
Timer state is stored server-side in `running_timers`.

---

## Start Timer

User selects:
- Project
- Type (WORK or TRAVEL)

System creates:

running_timers:
- user_id
- project_id
- entry_type
- start_timestamp
- break_seconds_total = 0
- is_on_break = false

---

## Running Timer Interface

The Home screen shows:
- Type badge (WORK/TRAVEL)
- Project name
- Start time
- Live elapsed time
- Buttons:
  - Stop
  - Switch to Work
  - Switch to Travel
  - Start Break
  - End Break

---

## 1-Tap Switch

Switching:
1. Stops current timer
2. Creates entry
3. Immediately starts new timer
4. Keeps same project
5. Uses server timestamp

No intermediate screens.

---

## Break Tracking

- Start Break → break_start_timestamp saved
- End Break → break seconds accumulated
- Applied only to WORK entries
- Rounded to minutes
- Break resets on switch

Break cannot exceed total duration.

---

## Midnight Handling

If timer crosses midnight:
- Entry is automatically split into multiple days
- Duration remains correct

---

# 🚗 KM Reimbursement

KM entries are manual and separate from timers.

Fields:
- Date
- Project
- KM
- KM rate (default from company settings)
- Notes

Calculation:
km_amount = km × km_rate

KM entries ignore overlap rules.

---

# 🔒 Validation Rules

## Overlap Validation

For WORK and TRAVEL entries:
- Same user
- Same date
- Time ranges must not overlap

Enforced server-side.

---

## Editing Rules

Employees:
- Can edit notes
- Cannot edit start/end times
- Cannot edit approved entries

Admins:
- Can edit everything
- Overlap still enforced

---

# 📶 Offline Support

Supported offline actions:
- Stop timer
- Switch timer
- Add KM entry

Behavior:
- Actions stored in IndexedDB
- Synced when connection restored
- User notified of sync status

Starting a timer requires online connection.

---

# 📊 Entries Screen

- Grouped by date
- Default load: last 14 days
- Infinite scroll backward

Per day totals:
- Work hours
- Travel hours
- KM
- KM €

---

# 📈 Reports (Admin)

Filters:
- Date range
- User
- Client
- Project
- Entry type

Outputs:
- Totals
- Paginated results
- CSV Export

CSV Columns:
- date
- user_name
- user_email
- client_name
- project_name
- entry_type
- start_time
- end_time
- break_minutes
- duration_minutes
- duration_hours_decimal
- km
- km_rate
- km_amount
- notes
- status

---

# 🧾 Invoicing Module

## Company Profile

Stores:
- Company name
- Address
- Email from
- IBAN
- VAT number
- Default rates
- Invoice prefix
- next_invoice_number

---

## Invoice Creation

Admin selects:
- Client
- Date range
- Optional project

System aggregates:
- Work hours × rate
- Travel hours × rate
- KM × rate

Creates invoice lines.

---

## Finalize Invoice

- Assign invoice_number (prefix + padded counter)
- Increment next_invoice_number safely
- Generate PDF
- Store PDF in Supabase Storage
- Mark entries as invoiced

---

## Send Invoice

- Server-side email via Edge Function
- PDF attached
- sent_at logged
- status = sent

Invoice statuses:
- draft
- sent
- paid
- cancelled

---

# 📋 Audit Log

All important actions logged in `audit_log`:

- entry create/update/delete
- project/client changes
- invoice creation/finalization/sending
- settings updates

Admin-only visibility.

---

# 🏗 Database Structure

Tables:
- profiles
- clients
- projects
- settings / company_profile
- entries
- running_timers
- invoices
- invoice_lines
- audit_log

Indexes:
- entries(user_id, date)
- entries(project_id)
- entries(entry_type)
- running_timers(user_id)
- invoices(client_id, issue_date)

---

# 🔐 Security (RLS)

profiles:
- user can access own
- admin full access

entries:
- employee CRUD only where user_id = auth.uid()
- admin full access

running_timers:
- same rule as entries

clients/projects:
- employee read-only
- admin full access

invoices/company_profile/audit_log:
- admin-only

---

# 📱 Progressive Web App

- Web manifest
- App icons
- Standalone mode
- Service worker caching
- Install button on supported devices

---

# 🧪 Regression Checklist

The system is complete when:

- Signup creates profile
- Timer start/stop works
- Switch creates correct entries
- Break time calculated correctly
- Midnight split works
- Offline queue syncs correctly
- Overlap validation blocks conflicts
- KM calculation correct
- Reports accurate
- CSV export correct
- Invoice PDF generated
- Invoice email sent
- Audit log records actions
- No security leaks
- No orphaned records

---

# 📌 License

Private business application.
All rights reserved.

---

# BILLR

Accurate time. Clean billing. No nonsense.

