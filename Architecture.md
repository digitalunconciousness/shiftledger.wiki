# Architecture

An overview of ShiftLedger's internals for developers and contributors.

---

## Tech Stack

- **Runtime**: Node.js 20+
- **Framework**: Express 4
- **Database**: SQLite via `better-sqlite3` (synchronous, fast, single-file)
- **Validation**: Zod — runtime schema validation for all API inputs
- **Logging**: Pino — structured JSON logging (with `pino-pretty` for development)
- **PDF Generation**: PDFKit — server-side PDF rendering
- **Auth**: Node.js `crypto` module — scrypt hashing, HMAC-SHA256 cookie signing
- **Frontend**: Vanilla JavaScript single-page app (no build step)
- **Charts**: Chart.js 4 (loaded from CDN)
- **Fonts**: IBM Plex Mono + Syne (Google Fonts CDN)

---

## Project Structure

```
shiftledger/
├── server.js           # Express server — all backend logic in one file
├── package.json        # Dependencies and metadata
├── install.sh          # Automated installer script
├── backup.sh           # SQLite backup script
├── public/
│   ├── index.html      # Entire frontend SPA (~1000 lines)
│   ├── manifest.json   # PWA manifest
│   ├── sw.js           # Service worker
│   ├── icon-192.svg    # App icon (192×192)
│   └── icon-512.svg    # App icon (512×512)
├── shifts.db           # SQLite database (created at runtime)
├── README.md           # Project documentation
└── .gitignore
```

The entire backend is a single `server.js` file (~600 lines). The frontend is a single `index.html` file (~1000 lines). There is no build step, transpilation, or bundling.

---

## Database Schema

ShiftLedger uses SQLite with WAL mode and foreign keys enabled. The schema is managed through a versioned migration system.

### Tables

**`meta`** — Tracks schema version
- `key` TEXT PRIMARY KEY
- `value` TEXT

**`users`** — User accounts
- `id` INTEGER PRIMARY KEY
- `username` TEXT UNIQUE
- `display_name` TEXT
- `password_hash` TEXT — format: `salt:derivedKey` (scrypt)
- `is_admin` INTEGER (0 or 1)
- `color` TEXT — hex color for UI identification
- `created_at` TEXT

**`sessions`** — Active login sessions
- `id` INTEGER PRIMARY KEY
- `user_id` INTEGER → `users(id)` ON DELETE CASCADE
- `token_hash` TEXT UNIQUE — SHA-256 hash of the session token
- `expires_at` TEXT
- `created_at` TEXT

**`shifts`** — Shift earnings records
- `id` INTEGER PRIMARY KEY
- `date` TEXT — `YYYY-MM-DD`
- `hourly_rate` REAL
- `hours_worked` REAL
- `tip_mode` TEXT — `'total'` or `'per_hour'`
- `tip_input` REAL — raw user input
- `total_tips` REAL — computed: tip_input × hours (if per_hour) or tip_input
- `wage_total` REAL — computed: hourly_rate × hours_worked
- `grand_total` REAL — computed: wage_total + total_tips
- `notes` TEXT
- `job_id` INTEGER → `jobs(id)` (nullable)
- `user_id` INTEGER → `users(id)` (nullable)
- `deleted_at` TEXT — null = active, timestamp = soft-deleted
- `created_at` TEXT

**`jobs`** — Employers / work locations
- `id` INTEGER PRIMARY KEY
- `name` TEXT
- `default_rate` REAL
- `color` TEXT
- `archived` INTEGER (0 or 1)
- `overtime_threshold` REAL (default 40)
- `overtime_multiplier` REAL (default 1.5)
- `created_at` TEXT

**`templates`** — Reusable shift configurations
- `id` INTEGER PRIMARY KEY
- `name` TEXT
- `job_id` INTEGER → `jobs(id)` (nullable)
- `hourly_rate` REAL
- `hours_worked` REAL
- `tip_mode` TEXT
- `tip_input` REAL
- `notes` TEXT
- `created_at` TEXT

**`goals`** — Income targets
- `id` INTEGER PRIMARY KEY
- `period` TEXT — `'weekly'` or `'monthly'`
- `target_amount` REAL
- `active` INTEGER (0 or 1)
- `created_at` TEXT

---

## Migration System

Migrations are defined as an array of functions in `server.js`. Each function runs the SQL needed to upgrade from the previous version.

```
v0 → v1: shifts, users, sessions tables + user_id/deleted_at/job_id columns on shifts
v1 → v2: jobs table
v2 → v3: templates table
v3 → v4: goals table
```

### How It Works

1. On startup, read `db_version` from the `meta` table (default: 0)
2. Run all migration functions from the current version to the latest
3. Each migration increments `db_version`
4. All migrations run inside a single transaction — if any fails, everything rolls back

### Safety Features

- `CREATE TABLE IF NOT EXISTS` prevents conflicts on re-runs
- The v1 migration checks `PRAGMA table_info()` before adding columns with `ALTER TABLE`
- Migrations are idempotent by design

---

## Authentication Flow

### Password Storage

1. Generate 16-byte random salt
2. Derive 64-byte key using `crypto.scrypt(password, salt, 64)`
3. Store as `salt:derivedKey` (both hex-encoded)

### Session Management

1. On login, generate 32-byte random token
2. Hash token with SHA-256 → store hash in `sessions` table
3. Sign the raw token with HMAC-SHA256 using `SESSION_SECRET`
4. Set signed token as `sl_session` cookie (HttpOnly, SameSite=Lax, 30-day Max-Age)

### Request Authentication

1. Parse `sl_session` cookie from request
2. Verify HMAC signature against `SESSION_SECRET`
3. SHA-256 hash the token
4. Look up hash in `sessions` table, joined with `users`
5. Check `expires_at > now()`
6. Attach user object to `req.user`

### Security Properties

- Raw tokens never stored server-side (only hashes)
- Timing-safe comparison for both password verification and cookie signature verification
- Session tokens are cryptographically random (256-bit)
- Cookies are HttpOnly (no JavaScript access) and SameSite=Lax (CSRF protection)

---

## Request Lifecycle

```
Client Request
    │
    ├── express.json() middleware (parse body)
    ├── express.static() (serve public/ files)
    ├── Request logger (Pino — logs method, URL, status, duration)
    │
    ├── Route handler
    │   ├── authMiddleware (verify session, attach req.user)
    │   ├── adminOnly (check req.user.is_admin) [if needed]
    │   ├── validate(schema) (Zod validation, attach req.validated) [if needed]
    │   └── Handler logic (DB queries, response)
    │
    └── Response
```

---

## Frontend Architecture

The frontend is a single HTML file containing inline CSS and JavaScript. No build tools, no framework.

### View System

Five views managed by a `showView(n)` function that toggles visibility:
1. **Log** — shift entry form
2. **Dashboard** — analytics and charts
3. **History** — shift table with CRUD
4. **Reports** — export/import UI
5. **Settings** — profile and user management

### State Management

- No formal state library — DOM is the source of truth
- API calls use `fetch()` with credentials
- On view switch, data is re-fetched from the API
- Theme preference stored in `localStorage`

### Chart Rendering

- Chart.js loaded from CDN
- Four chart instances created on dashboard load
- Chart type and data updated when the user selects a different trend view
- Charts destroyed and recreated on each dashboard refresh to prevent memory leaks

### Service Worker

- **Install**: caches the app shell (`/`, `/manifest.json`, `/icon-192.svg`)
- **Fetch strategy**:
  - API calls (`/api/*`): network-first, falls back to `{"error":"Offline"}` JSON
  - Static assets: cache-first, falls back to network (and caches the response)
- **Activate**: cleans up old cache versions

---

## Graceful Shutdown

The server handles `SIGTERM` and `SIGINT`:

1. Stop accepting new connections (`server.close()`)
2. Close the SQLite database connection (`db.close()`)
3. Exit cleanly
4. Forced exit after 5-second timeout if connections don't drain

This ensures clean shutdown when systemd stops the service and prevents database corruption.
