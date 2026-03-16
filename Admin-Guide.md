# Admin Guide

This page covers features available only to users with the **admin** role.

---

## Roles

ShiftLedger has two roles:

- **Admin** — full access: manage users, edit/delete any shift, access all settings
- **Regular** — can log/edit/delete their own shifts, view the shared dashboard, export data

The first account created during [[Getting Started|first-run setup]] is always an admin.

---

## User Management

Admins access user management from the **Settings** view (view 5).

### Creating a New User

1. Go to **Settings**
2. In the **User Management** section, fill in:
   - **Username** — alphanumeric and underscores, 2–50 characters, must be unique
   - **Display Name** — shown on shifts and in the UI
   - **Password** — minimum 4 characters
   - **Color** — optional; a color from the palette is auto-assigned if omitted
3. Click **Create User**

New users are created as **regular** (non-admin) by default. To promote a user to admin, use the API:

```bash
curl -X PUT http://localhost:3000/api/users/<USER_ID> \
  -H "Content-Type: application/json" \
  -H "Cookie: sl_session=<YOUR_SESSION>" \
  -d '{"is_admin": true}'
```

### Editing a User

Admins can update any user's:
- Display name
- Color
- Password
- Admin status (`is_admin: true/false`)

Regular users can only update their own display name, color, and password.

### Deleting a User

Admins can delete any user **except themselves** (self-deletion is blocked to prevent lockout). Deleting a user:
- Removes all their active sessions (logs them out immediately)
- Permanently deletes the user record
- **Does not** delete their shifts — shifts remain in the database with a `user_id` reference that no longer resolves (they'll show "Unknown" in the UI)

---

## Managing Jobs

Jobs represent employers or work locations. Any authenticated user can create jobs, but they're shared across all users.

### Creating a Job

1. In **Settings → Jobs**, fill in the Add Job form:
   - **Name** — the employer/location name (required)
   - **Default Rate** — auto-fills the hourly rate when this job is selected
   - **Color** — used for the job indicator dot in the history table
   - **Tips Paid As** — how tips are received for this job:
     - **Cash (Nightly)** — tips are given in cash at the end of each shift (default)
     - **On Paycheck** — tips are included in the paycheck
2. Click **Add Job**

When selecting a job on the Log Shift form, the hourly rate auto-fills from the job's default rate.

### Editing a Job

Click **Edit** on any job in the jobs list to open the Edit Job modal. All fields are editable:
- Job Name, Default Rate, Color
- OT Threshold — weekly hours before overtime kicks in (default: 40)
- OT Multiplier — pay multiplier for overtime hours (default: 1.5×)
- Tips Paid As — Cash (Nightly) or On Paycheck

### Tip Payment Method

The **Tips Paid As** setting controls how the paycheck estimator treats tips for shifts logged under this job:

- **Cash (Nightly)** — tips are excluded from the paycheck gross (you already received them), but tip taxes are still applied since cash tips are reported income. This means your estimated paycheck will be lower because it covers taxes on money you already took home.
- **On Paycheck** — tips are included in the paycheck gross alongside wages.

This is configured per-job, so if you have multiple jobs with different tip policies, each is handled correctly.

### Archiving a Job

Deleting a job actually **archives** it (sets `archived = 1`). Archived jobs no longer appear in the job dropdown but historical shifts retain their job association.

---

## Managing Goals

Goals are income targets that display as progress bars on the Dashboard.

### Creating a Goal

From the Dashboard, set a goal with:
- **Period** — `weekly` or `monthly`
- **Target Amount** — the dollar amount you're aiming for

Only one goal per period can be active at a time. Creating a new active goal for the same period automatically deactivates the previous one.

---

## Pay Period Configuration

Configure your pay period type in **Settings → Pay Period**:

- **Weekly** — resets every week on your configured start day
- **Biweekly** — every two weeks from an anchor date
- **Semimonthly** — 1st–15th and 16th–end of month
- **Monthly** — full calendar month

The pay week start day is also configurable (default: Monday).

---

## Tax & Deduction Rates

Configure tax rates in **Settings → Tax & Deduction Rates**. Default items:

- **Federal Income Tax** — 22%
- **State Income Tax** — 5%
- **Social Security** — 6.2%
- **Medicare** — 1.45%
- **Tip Tax (Self-Employment)** — 15.3%

You can adjust rates, add custom deductions with flat amounts, enable/disable individual items, and reorder them. These rates are used by the Paycheck Estimate card on the Dashboard.

> **Note:** These are rough estimates for budgeting purposes, not tax advice.

---

## Shift Ownership

- Every shift is tagged with the `user_id` of who created it
- Regular users can only edit/delete their own shifts
- Admins can edit/delete **any** user's shifts
- The History view shows a colored dot next to each shift indicating which user logged it
- Dashboard and History both support a user filter dropdown to view one user's data or all combined

---

## Session Management

- Sessions are stored server-side in the `sessions` table
- Each session has a 30-day expiration
- Session tokens are signed with HMAC-SHA256 using the `SESSION_SECRET`
- Tokens are stored as SHA-256 hashes in the database (the raw token is never persisted)
- Deleting a user invalidates all their sessions immediately
- Logging out deletes the specific session from the database
