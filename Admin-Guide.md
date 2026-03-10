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

1. In the **Log Shift** view, the job dropdown has an option to add a new job
2. Fill in:
   - **Name** — the employer/location name (required)
   - **Default Rate** — auto-fills the hourly rate when this job is selected
   - **Color** — used for the job indicator dot in the history table
   - **Overtime Threshold** — weekly hours before overtime kicks in (default: 40)
   - **Overtime Multiplier** — pay multiplier for overtime hours (default: 1.5×)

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
