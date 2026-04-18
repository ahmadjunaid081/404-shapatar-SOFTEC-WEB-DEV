# FairGig — Technical Architecture Document v1.0

| Field | Value |
|---|---|
| Version | 1.0 — Initial Release |
| Date | April 2026 |
| Companion | PRD v1.0 |
| Competition | SOFTEC 2026 — Web Dev Track |
| Status | **APPROVED FOR DEVELOPMENT** |

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Recommended Tech Stack](#2-recommended-tech-stack)
3. [Service Breakdown](#3-service-breakdown)
4. [Data Schema](#4-data-schema)
5. [Entity Relationship Diagram](#5-entity-relationship-diagram)
6. [State Management](#6-state-management)
7. [API Flow & Inter-Service Communication](#7-api-flow--inter-service-communication)
8. [Authentication & Authorisation Flow](#8-authentication--authorisation-flow)
9. [File Storage Architecture](#9-file-storage-architecture)
10. [Anomaly Detection Logic](#10-anomaly-detection-logic)
11. [Analytics Privacy Architecture](#11-analytics-privacy-architecture)
12. [Environment & Port Map](#12-environment--port-map)
13. [API Contract Reference](#13-api-contract-reference)
14. [Security Hardening Checklist](#14-security-hardening-checklist)
15. [Seeding Strategy](#15-seeding-strategy)
16. [Revision History](#16-revision-history)

---

## 1. Architecture Overview

FairGig is a **polyglot microservices** system. Services are logically separated with REST boundaries and communicate over HTTP. There is no Docker compulsion — each service is independently runnable with a single command.

```
┌─────────────────────────────────────────────────────────────────┐
│                        BROWSER CLIENT                           │
│                    React SPA (Vite + TS)                        │
│              Zustand · React Query · Axios                      │
└──────────────────────────┬──────────────────────────────────────┘
                           │  HTTPS  (dev: HTTP)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      NGINX / DEV PROXY                          │
│            Route prefix → upstream service                      │
│   /api/auth        → :8001   Auth Service        (FastAPI)      │
│   /api/earnings    → :8002   Earnings Service    (FastAPI)      │
│   /api/anomaly     → :8003   Anomaly Service     (FastAPI)      │
│   /api/grievance   → :8004   Grievance Service   (Node/Express) │
│   /api/analytics   → :8005   Analytics Service   (FastAPI)      │
│   /api/certificate → :8006   Certificate Renderer(FastAPI)      │
└──────┬──────┬──────┬──────┬───────┬──────────────────┬─────────┘
       │      │      │      │       │                  │
    :8001  :8002  :8003  :8004   :8005              :8006
       │      │             │       │
       ▼      ▼             ▼       ▼
  ┌─────────────────┐  ┌──────────────────┐
  │   PostgreSQL     │  │   PostgreSQL      │
  │   (shared DB)    │  │   (grievance DB)  │
  │   Port 5432      │  │   Port 5433       │
  └─────────────────┘  └──────────────────┘
```

### Design Principles

- **Single Responsibility:** each service owns exactly one bounded context.
- **No shared code at runtime:** services share nothing at the process level. Types may be duplicated across services — that is intentional.
- **Fail-safe defaults:** if the Anomaly Service is unavailable, the Earnings Service logs the shift and enqueues the anomaly check for retry. The user flow is never blocked.
- **Privacy by default:** the Analytics Service never issues raw worker rows. Every query is aggregate-only at the SQL level.
- **Stateless services:** all services are stateless. Session state lives in JWT cookies on the client.

---

## 2. Recommended Tech Stack

### 2.1 Frontend

| Concern | Choice | Version | Rationale |
|---|---|---|---|
| Framework | **React** | 18.x | Competition allows React or Angular; React's ecosystem and concurrent rendering make it the stronger choice for a data-heavy dashboard |
| Language | **TypeScript** | 5.x | End-to-end type safety; catches API contract mismatches at compile time |
| Build tool | **Vite** | 5.x | Sub-second HMR; superior to CRA for large projects |
| Routing | **React Router** | 6.x | File-like nested routes; `loader` pattern reduces waterfall requests |
| Server state | **TanStack Query (React Query)** | 5.x | Handles caching, background refetch, stale-while-revalidate for all API calls |
| Client state | **Zustand** | 4.x | Minimal boilerplate; scoped stores per domain (auth, UI); no context hell |
| HTTP client | **Axios** | 1.x | Interceptor support for JWT refresh logic; better than fetch for complex retry |
| Charts | **Recharts** | 2.x | Declarative, composable, accessible; built on D3 internals |
| Forms | **React Hook Form + Zod** | 7.x / 3.x | Zero-re-render form handling; Zod schema shared with backend TS types |
| Styling | **Tailwind CSS** | 3.x | Utility-first; no runtime CSS-in-JS overhead; purges unused classes |
| Component library | **shadcn/ui** | latest | Unstyled, accessible Radix primitives; fits Tailwind perfectly |
| Icons | **Lucide React** | latest | Consistent, tree-shakable icon set |
| PDF/Print | **Browser `@media print` CSS** | — | Certificate renderer is HTML; no PDF library needed |

### 2.2 Backend Services

| Service | Runtime | Framework | Rationale |
|---|---|---|---|
| Auth Service | Python 3.12 | **FastAPI** | Mandatory FastAPI slot; Pydantic v2 for request validation; async-native |
| Earnings Service | Python 3.12 | **FastAPI** | Tight coupling with anomaly service (same language); SQLAlchemy 2.x ORM |
| Anomaly Service | Python 3.12 | **FastAPI** | Mandatory per spec; NumPy/SciPy for Z-score; clean separation of ML logic |
| Grievance Service | Node.js 20 LTS | **Express 4** | Mandatory Node.js per spec; Prisma ORM for type-safe queries |
| Analytics Service | Python 3.12 | **FastAPI** | Aggregate SQL queries; pandas for in-memory groupby when needed |
| Certificate Renderer | Python 3.12 | **FastAPI** | Jinja2 templating for HTML certificate; lightweight, no extra runtime |

### 2.3 Database

| Concern | Choice | Rationale |
|---|---|---|
| Primary RDBMS | **PostgreSQL 16** | ACID transactions for financial data; window functions for analytics; JSON(B) support for tags/flags; free, battle-tested |
| Schema management | **Alembic** (Python) / **Prisma Migrate** (Node) | Version-controlled migrations; no manual DDL drift |
| Query approach | **SQLAlchemy 2.x** (async) for Python services; **Prisma** for Node | Type-safe queries; prevents raw SQL injection surface |
| Database split | Auth + Earnings + Analytics + Anomaly + Certificate → `fairgig_main` (port 5432); Grievance → `fairgig_grievance` (port 5433) | Grievance service is Node/Prisma; isolating its DB avoids cross-ORM complexity |
| Seeding | Python scripts using SQLAlchemy; Prisma seed for grievance DB | Reproducible with a single `python seed.py` command |

**Why PostgreSQL over alternatives:**

- **vs MongoDB:** Financial data has strong relational structure (worker → earnings → anomaly flags). Schema flexibility is a liability, not a feature, here.
- **vs MySQL:** PostgreSQL's `PERCENTILE_CONT` window function is used directly for median calculations. MySQL 8 supports this but PostgreSQL's JSON(B) support for the `affected_record_ids` and `tags` columns is more mature.
- **vs SQLite:** Not suitable for concurrent multi-service writes in production or even local multi-process dev.

### 2.4 Authentication

| Concern | Choice | Detail |
|---|---|---|
| Algorithm | **JWT (RS256)** | Auth Service signs with private RSA key; all other services verify with public key only — no shared secret |
| Access token TTL | **15 minutes** | Short window limits blast radius of a stolen token |
| Refresh token TTL | **7 days** | Stored HttpOnly, Secure, SameSite=Strict cookie |
| Password hashing | **bcrypt** | Cost factor 12 (≈ 250 ms on commodity hardware — slow enough to deter brute force) |
| Token storage | **HttpOnly cookie** (refresh) + **memory** (access) | Access token lives in Zustand store in memory; never localStorage; cleared on tab close |
| Refresh flow | Silent Axios interceptor | On 401, interceptor calls `/api/auth/refresh`, stores new access token in memory, retries original request |

### 2.5 Infrastructure (Dev)

| Concern | Choice |
|---|---|
| Dev proxy | Vite `proxy` config → each service port |
| Process manager | `concurrently` npm package to start all services from repo root |
| Environment variables | `.env` files per service; `.env.example` committed; `.env` gitignored |
| CORS | Each service explicitly allows `http://localhost:5173` (Vite dev origin) |

---

## 3. Service Breakdown

### 3.1 Auth Service — `POST :8001`

**Runtime:** Python 3.12 · FastAPI · SQLAlchemy 2 (async) · python-jose · passlib[bcrypt]

**Responsibilities:**
- User registration with role assignment
- Login → issue RS256 JWT access token + refresh token cookie
- Token refresh endpoint
- Token revocation (refresh token blocklist in DB)
- Public key endpoint (`GET /auth/jwks`) so other services can verify tokens without calling Auth Service on every request

**Key files:**
```
auth-service/
├── main.py
├── routers/
│   ├── auth.py          # /register, /login, /refresh, /logout
│   └── jwks.py          # /.well-known/jwks.json
├── models/
│   ├── user.py          # SQLAlchemy User model
│   └── token_blocklist.py
├── schemas/
│   └── auth.py          # Pydantic request/response schemas
├── core/
│   ├── security.py      # JWT sign/verify, bcrypt helpers
│   └── config.py        # Settings from env vars
├── db/
│   └── session.py       # Async engine + session factory
├── alembic/             # Migrations
├── .env.example
├── requirements.txt
└── README.md            # Single start command: uvicorn main:app --reload --port 8001
```

---

### 3.2 Earnings Service — `POST :8002`

**Runtime:** Python 3.12 · FastAPI · SQLAlchemy 2 (async) · python-multipart (file uploads)

**Responsibilities:**
- CRUD for shift/earnings records
- CSV bulk import with per-row validation
- Screenshot file upload (stored to `/uploads/screenshots/{worker_id}/`)
- Verification queue management (status transitions)
- After each new/updated record: async HTTP call to Anomaly Service (`POST :8003/detect`) — fire-and-forget with retry on failure
- City-wide median calculation (delegated to Analytics Service)

**Key files:**
```
earnings-service/
├── main.py
├── routers/
│   ├── earnings.py      # CRUD, CSV import, screenshot upload
│   └── verification.py  # Verifier queue endpoints
├── models/
│   └── earnings.py      # SQLAlchemy EarningsRecord model
├── schemas/
│   └── earnings.py      # Pydantic schemas (EarningsCreate, EarningsResponse, etc.)
├── core/
│   ├── csv_parser.py    # CSV validation logic
│   ├── anomaly_client.py# HTTP client to Anomaly Service
│   └── config.py
├── db/
│   └── session.py
├── uploads/             # Local file storage (gitignored)
├── alembic/
├── .env.example
├── requirements.txt
└── README.md            # uvicorn main:app --reload --port 8002
```

---

### 3.3 Anomaly Service — `POST :8003`

**Runtime:** Python 3.12 · FastAPI · NumPy · SciPy

**Responsibilities:**
- Accept earnings history payload → return array of anomaly flags
- Expose `POST /detect` as a fully documented, judge-callable endpoint
- No database dependency (stateless: all data comes in the request payload)
- Detection algorithms: Z-score on per-platform deduction rate; month-on-month income delta

**Key files:**
```
anomaly-service/
├── main.py
├── routers/
│   └── detect.py        # POST /detect
├── schemas/
│   └── detect.py        # EarningsRecord, AnomalyFlag Pydantic models
├── core/
│   ├── deduction_spike.py  # Z-score detector
│   └── income_drop.py      # MoM delta detector
├── .env.example
├── requirements.txt
└── README.md            # uvicorn main:app --reload --port 8003
```

---

### 3.4 Grievance Service — `POST :8004`

**Runtime:** Node.js 20 LTS · Express 4 · Prisma 5 · Zod (validation)

**Responsibilities:**
- Complaint CRUD (worker-facing)
- Tagging and keyword-based tag suggestion on submit
- Cluster creation and management (advocate-facing)
- Escalation workflow state machine: `open → escalated → resolved`
- Owns its own PostgreSQL database (`fairgig_grievance`)

**Key files:**
```
grievance-service/
├── src/
│   ├── index.ts         # Express app bootstrap
│   ├── routes/
│   │   ├── complaints.ts
│   │   └── clusters.ts
│   ├── controllers/
│   │   ├── complaints.controller.ts
│   │   └── clusters.controller.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts  # Verifies JWT using Auth Service public key
│   │   └── validate.middleware.ts
│   ├── schemas/
│   │   └── complaint.schema.ts # Zod schemas
│   └── lib/
│       ├── prisma.ts
│       └── tagger.ts    # Keyword → tag mapping
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── .env.example
├── package.json
└── README.md            # npm run dev  (starts on port 8004)
```

---

### 3.5 Analytics Service — `POST :8005`

**Runtime:** Python 3.12 · FastAPI · SQLAlchemy 2 (async) · pandas (optional, in-memory groupby)

**Responsibilities:**
- Aggregate-only queries against `fairgig_main` database
- Commission rate trend by platform + month
- Income distribution by city zone (with k-anonymity enforcement at SQL level)
- Top grievance categories (calls Grievance Service via HTTP)
- Vulnerability flag list (workers with >20% MoM drop — returns counts, not identities)
- CSV export endpoint for advocate reports

**Critical constraint:** this service has **read-only** access to `fairgig_main`. It uses a dedicated `analytics_reader` PostgreSQL role with `SELECT` privilege only — it cannot `INSERT`, `UPDATE`, or `DELETE`.

**Key files:**
```
analytics-service/
├── main.py
├── routers/
│   ├── advocate.py      # Advocate panel KPI endpoints
│   └── worker.py        # City-wide median for worker dashboard
├── core/
│   ├── k_anonymity.py   # Suppression logic
│   ├── vulnerability.py # MoM drop detector (aggregate)
│   └── config.py
├── db/
│   └── session.py       # Read-only connection string
├── alembic/             # Read-only: no migrations (owns no tables)
├── .env.example
├── requirements.txt
└── README.md            # uvicorn main:app --reload --port 8005
```

---

### 3.6 Certificate Renderer — `POST :8006`

**Runtime:** Python 3.12 · FastAPI · Jinja2

**Responsibilities:**
- Accept worker ID + date range → fetch verified earnings from Earnings Service
- Render a Jinja2 HTML template with earnings data
- Return the HTML as a response (browser prints it)
- Generate a deterministic FairGig reference number: `FG-{YEAR}-{WORKER_ID_HASH_6}-{DATE_RANGE_HASH_4}`
- Block certificate generation if fewer than 1 verified record exists in range

**Key files:**
```
certificate-service/
├── main.py
├── routers/
│   └── certificate.py
├── templates/
│   └── certificate.html  # Jinja2 template with @media print CSS
├── core/
│   ├── earnings_client.py  # HTTP client to Earnings Service
│   └── reference.py        # Reference number generator
├── .env.example
├── requirements.txt
└── README.md             # uvicorn main:app --reload --port 8006
```

---

## 4. Data Schema

### 4.1 Database: `fairgig_main` (PostgreSQL, port 5432)

---

#### Table: `users`

```sql
CREATE TABLE users (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320)    NOT NULL UNIQUE,
    password_hash   VARCHAR(72)     NOT NULL,                   -- bcrypt output, always 60 chars; 72 char col for safety
    full_name       VARCHAR(200)    NOT NULL,
    role            VARCHAR(20)     NOT NULL                    -- CHECK below
                        CHECK (role IN ('worker', 'verifier', 'advocate')),
    city_zone       VARCHAR(100)    REFERENCES city_zones(name),-- nullable; worker sets on profile
    platform_primary VARCHAR(100),                              -- nullable; e.g. 'Careem'
    worker_category VARCHAR(50),                                -- 'delivery_rider' | 'ride_hailing' | 'domestic' | 'freelance' | 'other'
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email    ON users(email);
CREATE INDEX idx_users_role     ON users(role);
CREATE INDEX idx_users_zone     ON users(city_zone);
```

**Column notes:**
- `id`: UUID v4 — not sequential integers, preventing enumeration attacks.
- `password_hash`: bcrypt output stored as-is; never decrypted.
- `role`: enforced at DB level by CHECK constraint AND at application level by JWT claims — defence in depth.
- `city_zone`: foreign key to `city_zones.name` — denormalised string key for readability in analytics queries.
- `worker_category`: used by Analytics Service for like-for-like median comparison.

---

#### Table: `token_blocklist`

```sql
CREATE TABLE token_blocklist (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    jti         VARCHAR(36) NOT NULL UNIQUE,  -- JWT ID claim
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_token_blocklist_jti        ON token_blocklist(jti);
CREATE INDEX idx_token_blocklist_expires    ON token_blocklist(expires_at);
```

**Notes:** Auth Service periodically purges rows where `expires_at < NOW()`. JTI is checked on every refresh token use.

---

#### Table: `city_zones`

```sql
CREATE TABLE city_zones (
    id          SERIAL      PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,   -- 'Gulberg', 'DHA', 'Saddar' etc.
    city        VARCHAR(100) NOT NULL,           -- 'Lahore', 'Karachi', 'Islamabad'
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Seeded data (v1 — static):**

| name | city |
|---|---|
| Gulberg | Lahore |
| DHA Lahore | Lahore |
| Johar Town | Lahore |
| Model Town | Lahore |
| Saddar Lahore | Lahore |
| Clifton | Karachi |
| DHA Karachi | Karachi |
| Gulshan-e-Iqbal | Karachi |
| F-6 | Islamabad |
| F-10 | Islamabad |
| G-10 | Islamabad |

---

#### Table: `earnings_records`

```sql
CREATE TABLE earnings_records (
    id                  UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    worker_id           UUID            NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform            VARCHAR(100)    NOT NULL,
    shift_date          DATE            NOT NULL CHECK (shift_date <= CURRENT_DATE),
    hours_worked        NUMERIC(5,2)    NOT NULL CHECK (hours_worked > 0),
    gross_earned        NUMERIC(12,2)   NOT NULL CHECK (gross_earned >= 0),
    deductions          NUMERIC(12,2)   NOT NULL CHECK (deductions >= 0),
    net_received        NUMERIC(12,2)   NOT NULL CHECK (net_received >= 0),
    deduction_rate      NUMERIC(6,4)    GENERATED ALWAYS AS
                            (CASE WHEN gross_earned > 0
                             THEN ROUND(deductions / gross_earned, 4)
                             ELSE 0 END) STORED,
    has_inconsistency   BOOLEAN         NOT NULL DEFAULT FALSE,
    inconsistency_note  TEXT,
    verification_status VARCHAR(20)     NOT NULL DEFAULT 'unverified'
                            CHECK (verification_status IN
                                ('unverified','pending','verified','discrepancy','unverifiable')),
    screenshot_path     VARCHAR(500),
    discrepancy_note    TEXT,
    import_source       VARCHAR(10)     NOT NULL DEFAULT 'manual'
                            CHECK (import_source IN ('manual','csv')),
    anomaly_checked     BOOLEAN         NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_earnings_worker_id     ON earnings_records(worker_id);
CREATE INDEX idx_earnings_shift_date    ON earnings_records(worker_id, shift_date);
CREATE INDEX idx_earnings_platform      ON earnings_records(platform);
CREATE INDEX idx_earnings_vstatus       ON earnings_records(verification_status);
CREATE INDEX idx_earnings_zone_cat      ON earnings_records
    JOIN users ON earnings_records.worker_id = users.id  -- use a view or denormalise zone into record
    -- See note below
;
```

**Notes on `deduction_rate`:** stored as a generated column so it is always consistent and can be indexed/queried without recalculation. Analytics queries GROUP BY this column directly.

**Note on zone in analytics:** rather than a join on every analytics query, a partial denormalisation is used: the Analytics Service's aggregate query joins `earnings_records` with `users` on `worker_id`. The `users.city_zone` and `users.worker_category` columns are used for grouping. This is acceptable since those fields are stable reference data.

---

#### Table: `anomaly_flags`

```sql
CREATE TABLE anomaly_flags (
    id                  UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    worker_id           UUID            NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    flag_type           VARCHAR(30)     NOT NULL
                            CHECK (flag_type IN ('deduction_spike', 'income_drop')),
    severity            VARCHAR(10)     NOT NULL
                            CHECK (severity IN ('low', 'medium', 'high')),
    explanation         TEXT            NOT NULL,
    affected_record_ids JSONB           NOT NULL DEFAULT '[]',  -- array of UUID strings
    is_dismissed        BOOLEAN         NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_anomaly_worker_id      ON anomaly_flags(worker_id);
CREATE INDEX idx_anomaly_dismissed      ON anomaly_flags(worker_id, is_dismissed);
```

---

### 4.2 Database: `fairgig_grievance` (PostgreSQL, port 5433)

#### Table: `complaints` (Prisma schema)

```prisma
model Complaint {
  id          String    @id @default(uuid())
  workerId    String    @map("worker_id")       // UUID from users table in main DB — no FK (cross-DB)
  platform    String    @db.VarChar(100)
  category    Category
  description String    @db.VarChar(500)
  status      Status    @default(OPEN)
  tags        String[]  @default([])            // PostgreSQL text array
  clusterId   String?   @map("cluster_id")
  cluster     Cluster?  @relation(fields: [clusterId], references: [id])
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")

  @@index([workerId])
  @@index([platform, category])
  @@index([status])
  @@index([clusterId])
  @@map("complaints")
}

enum Category {
  COMMISSION
  DEACTIVATION
  PAYMENT_DELAY
  OTHER
}

enum Status {
  OPEN
  ESCALATED
  RESOLVED
}
```

#### Table: `clusters` (Prisma schema)

```prisma
model Cluster {
  id          String      @id @default(uuid())
  label       String      @db.VarChar(200)
  createdBy   String      @map("created_by")   // Advocate's user UUID from main DB
  status      Status      @default(OPEN)
  complaints  Complaint[]
  createdAt   DateTime    @default(now()) @map("created_at")
  updatedAt   DateTime    @updatedAt @map("updated_at")

  @@map("clusters")
}
```

**Note on cross-database referencing:** `workerId` in `complaints` and `createdBy` in `clusters` reference UUIDs from `fairgig_main.users`. There is no database-level FK constraint across databases. Referential integrity is enforced at the application layer: the Grievance Service validates the JWT and extracts `user_id` from the verified token — no external lookup needed.

---

## 5. Entity Relationship Diagram

```
fairgig_main
─────────────────────────────────────────────────────────────

 city_zones              users
 ───────────             ──────────────────────────────────────
 id (PK)                 id (PK, UUID)
 name (UNIQUE) ◄────────  city_zone (FK → city_zones.name)
 city                    email (UNIQUE)
 created_at              password_hash
                         full_name
                         role ── CHECK(worker|verifier|advocate)
                         platform_primary
                         worker_category
                         is_active
                         created_at
                         updated_at
                             │
               ┌────────────┴─────────────────┐
               │                              │
 earnings_records                      anomaly_flags
 ─────────────────────────             ─────────────────────────
 id (PK, UUID)                         id (PK, UUID)
 worker_id (FK → users.id) ◄──────────  worker_id (FK → users.id)
 platform                              flag_type
 shift_date                            severity
 hours_worked                          explanation
 gross_earned                          affected_record_ids (JSONB)
 deductions                            is_dismissed
 net_received                          created_at
 deduction_rate (GENERATED)
 has_inconsistency
 verification_status
 screenshot_path
 discrepancy_note
 import_source
 anomaly_checked
 created_at
 updated_at

 token_blocklist
 ─────────────────────────
 id (PK, UUID)
 jti (UNIQUE)
 expires_at
 created_at


fairgig_grievance
─────────────────────────────────────────────────────────────

 clusters                       complaints
 ─────────────────────────      ──────────────────────────────────
 id (PK, UUID)                  id (PK, UUID)
 label                          worker_id  (app-enforced, no DB FK)
 created_by (app-enforced)      platform
 status                         category ── ENUM
 created_at                     description
 updated_at                     status ── ENUM
        │                       tags (text[])
        └──────────────────────  cluster_id (FK → clusters.id, nullable)
                                created_at
                                updated_at
```

---

## 6. State Management

### 6.1 State Taxonomy

State in FairGig is classified into three tiers:

| Tier | What lives here | Tool |
|---|---|---|
| **Server state** | All API data: earnings records, analytics KPIs, anomaly flags, grievances, verification queue | TanStack Query |
| **Client state** | Auth (current user + access token in memory), active UI filters, modal open/close, selected date ranges | Zustand |
| **Form state** | Draft form values, field validation errors, submission status | React Hook Form |

### 6.2 Zustand Store Structure

```typescript
// stores/authStore.ts
interface AuthState {
  user: {
    id: string;
    email: string;
    fullName: string;
    role: 'worker' | 'verifier' | 'advocate';
    cityZone: string | null;
    workerCategory: string | null;
  } | null;
  accessToken: string | null;       // In memory only — never localStorage
  setAuth: (user: AuthState['user'], token: string) => void;
  clearAuth: () => void;
}

// stores/uiStore.ts
interface UIState {
  dashboardDateRange: { from: Date; to: Date };
  setDashboardDateRange: (range: { from: Date; to: Date }) => void;
  earningsViewMode: 'weekly' | 'monthly';
  setEarningsViewMode: (mode: 'weekly' | 'monthly') => void;
  certificateDateRange: { from: Date; to: Date } | null;
  setCertificateDateRange: (range: { from: Date; to: Date } | null) => void;
}
```

### 6.3 TanStack Query Key Conventions

Query keys are structured as arrays following the pattern `[resource, scope, params]`:

```typescript
// Earnings
['earnings', 'list', { workerId, from, to }]
['earnings', 'record', recordId]
['earnings', 'verification-queue']          // verifier only

// Analytics
['analytics', 'worker-dashboard', workerId]
['analytics', 'city-median', { zone, category }]
['analytics', 'advocate', 'commission-trend', { platform, months }]
['analytics', 'advocate', 'vulnerability-flags']
['analytics', 'advocate', 'zone-distribution']

// Grievances
['grievances', 'list', { page, status }]
['grievances', 'clusters', clusterId]

// Anomaly
['anomaly', 'flags', workerId]
```

**Stale times:**
- Worker dashboard analytics: `staleTime: 30_000` (30 s polling equivalent)
- Verification queue: `staleTime: 10_000` (verifier needs near-real-time)
- City-wide median: `staleTime: 300_000` (5 min — aggregate changes slowly)
- Advocate KPIs: `staleTime: 60_000`

### 6.4 Component State Ownership

```
App (Router)
├── AuthGuard                     reads: authStore.user
│   ├── WorkerLayout
│   │   ├── DashboardPage         query: ['earnings','list',...], ['analytics','worker-dashboard',...]
│   │   │   ├── EarningsTrendChart  reads: query data (pure display)
│   │   │   ├── HourlyRateWidget    reads: query data
│   │   │   ├── MedianCompare       query: ['analytics','city-median',...]
│   │   │   └── AnomalyAlerts       query: ['anomaly','flags', workerId]
│   │   ├── LogShiftPage          form: React Hook Form; mutation: POST /earnings
│   │   ├── ShiftHistoryPage      query: ['earnings','list',...]
│   │   └── CertificatePage       reads: uiStore.certificateDateRange
│   │
│   ├── VerifierLayout
│   │   └── VerificationQueuePage query: ['earnings','verification-queue']
│   │
│   └── AdvocateLayout
│       ├── AnalyticsPanelPage    query: ['analytics','advocate',...]
│       └── GrievancesPage        query: ['grievances','list',...]
│
└── PublicLayout
    ├── LoginPage                 form: React Hook Form; sets authStore on success
    └── RegisterPage              form: React Hook Form
```

---

## 7. API Flow & Inter-Service Communication

### 7.1 Request Lifecycle (Standard Authenticated Request)

```
Browser
  │
  │  1. User action (e.g. "Log Shift" form submit)
  │
  ▼
React Hook Form (client-side Zod validation)
  │
  │  2. Axios POST /api/earnings/shifts
  │     Authorization: Bearer <access_token>
  │
  ▼
Vite Proxy / NGINX
  │
  │  3. Routes to Earnings Service :8002
  │
  ▼
Earnings Service
  │
  │  4. FastAPI middleware: verify JWT signature using Auth Service public key (cached)
  │  5. Extract user_id + role from claims
  │  6. Validate request body via Pydantic schema
  │  7. Check business rules (date not future, values non-negative, etc.)
  │  8. Write to PostgreSQL (async SQLAlchemy)
  │  9. Fire-and-forget: POST :8003/detect { worker_id, earnings_history }
  │
  ▼
  │  10. Return HTTP 201 { record }
  │
  ▼
TanStack Query mutation
  │
  │  11. invalidateQueries(['earnings', 'list', ...])
  │      invalidateQueries(['analytics', 'worker-dashboard', ...])
  │
  ▼
Dashboard re-renders with fresh data
```

### 7.2 JWT Refresh Flow

```
Axios Request Interceptor (runs on every request)
  │
  │  Attach: Authorization: Bearer <accessToken from Zustand>
  │
  ▼
API Response
  │
  ├─ HTTP 200 → return response normally
  │
  └─ HTTP 401 (access token expired)
       │
       │  POST /api/auth/refresh
       │  (cookie: refresh_token sent automatically — HttpOnly)
       │
       ▼
     Auth Service
       │
       │  1. Read refresh token from cookie
       │  2. Check token_blocklist (JTI not revoked)
       │  3. Check expiry (≤ 7 days)
       │  4. Issue new access token (15 min RS256 JWT)
       │  5. Return { accessToken }
       │
       ▼
     Axios Response Interceptor
       │
       │  6. Store new accessToken in Zustand authStore
       │  7. Retry original failed request with new token
       │
       ▼
     Original request succeeds — user sees nothing
```

### 7.3 Anomaly Detection Inter-Service Call

```
Earnings Service (after saving new record)
  │
  │  Async task (not blocking the HTTP response):
  │  POST http://localhost:8003/detect
  │  {
  │    "worker_id": "uuid",
  │    "records": [
  │      {
  │        "id": "uuid",
  │        "platform": "Careem",
  │        "shift_date": "2026-03-15",
  │        "gross_earned": 4500.00,
  │        "deductions": 1395.00,
  │        "net_received": 3105.00,
  │        "deduction_rate": 0.3100
  │      },
  │      ... (all records for this worker, this platform)
  │    ]
  │  }
  │
  ▼
Anomaly Service
  │
  │  Runs deduction_spike detector (Z-score)
  │  Runs income_drop detector (MoM delta)
  │
  │  Returns:
  │  {
  │    "flags": [
  │      {
  │        "type": "deduction_spike",
  │        "severity": "high",
  │        "explanation": "Your deduction rate on Careem jumped from 19% to 31% ...",
  │        "affected_record_ids": ["uuid-of-latest-record"]
  │      }
  │    ]
  │  }
  │
  ▼
Earnings Service
  │
  │  For each flag in response:
  │  INSERT INTO anomaly_flags (worker_id, flag_type, severity, explanation, affected_record_ids)
  │
  │  UPDATE earnings_records SET anomaly_checked = TRUE WHERE id = <record_id>
  │
  ▼
Worker dashboard re-fetches anomaly flags on next poll (staleTime: 30s)
```

### 7.4 Certificate Generation Flow

```
Browser (Worker, CertificatePage)
  │
  │  POST /api/certificate/generate
  │  { worker_id, date_from, date_to }
  │  Authorization: Bearer <token>
  │
  ▼
Certificate Service :8006
  │
  │  1. Verify JWT, confirm role = worker, confirm worker_id = token.sub
  │  2. GET http://localhost:8002/internal/earnings/verified
  │     ?worker_id=<id>&from=<date>&to=<date>
  │     X-Internal-Secret: <shared secret between services>
  │
  ▼
Earnings Service :8002 (internal endpoint)
  │
  │  Returns: list of verified earnings records in range
  │
  ▼
Certificate Service :8006
  │
  │  3. If len(records) == 0 → raise HTTP 422
  │  4. Compute totals: sum(gross), sum(deductions), sum(net)
  │  5. Generate reference number: FG-2026-{hash6}-{hash4}
  │  6. Render Jinja2 template → HTML string
  │  7. Return Response(content=html, media_type="text/html")
  │
  ▼
Browser renders HTML → user clicks Print
```

### 7.5 Analytics Service — Grievance Data Flow

The Analytics Service needs complaint category counts from the Grievance Service for the "top complaint categories this week" KPI:

```
Analytics Service :8005
  │
  │  GET http://localhost:8004/internal/complaints/category-counts
  │  ?since=<7-days-ago>
  │  X-Internal-Secret: <shared secret>
  │
  ▼
Grievance Service :8004
  │
  │  SELECT category, COUNT(*) as count
  │  FROM complaints
  │  WHERE created_at >= $1
  │  GROUP BY category
  │  ORDER BY count DESC
  │
  │  Returns: [{ category: 'COMMISSION', count: 14 }, ...]
  │
  ▼
Analytics Service merges with its own KPI response and returns to frontend
```

---

## 8. Authentication & Authorisation Flow

### 8.1 RS256 Key Distribution

```
On startup, Auth Service:
  1. Loads RSA private key from env: AUTH_PRIVATE_KEY_PATH
  2. Exposes: GET /api/auth/.well-known/jwks.json
     → { keys: [{ kty, n, e, kid, alg: "RS256", use: "sig" }] }

All other services on startup:
  1. Fetch JWKS from Auth Service (with retry + backoff)
  2. Cache public key(s) in memory
  3. Re-fetch every 24 hours or on kid mismatch

Per request (all services except Auth):
  middleware:
    1. Extract Bearer token from Authorization header
    2. Decode JWT header → get kid
    3. Find matching public key in cache
    4. Verify signature (RS256)
    5. Check exp claim (not expired)
    6. Check iss claim = "fairgig-auth"
    7. Check jti not in local blocklist cache (refreshed every 60s from DB)
    8. Attach decoded { sub: user_id, role, email } to request context
```

### 8.2 Role-Based Access Control Matrix

| Endpoint | Worker | Verifier | Advocate |
|---|---|---|---|
| `POST /earnings/shifts` | ✅ Own only | ❌ | ❌ |
| `GET /earnings/shifts` | ✅ Own only | ❌ | ❌ |
| `POST /earnings/import` | ✅ Own only | ❌ | ❌ |
| `GET /earnings/verification-queue` | ❌ | ✅ | ❌ |
| `PATCH /earnings/{id}/verify` | ❌ | ✅ | ❌ |
| `GET /earnings/{id}/screenshot` | ✅ Own only | ✅ | ❌ |
| `POST /detect` | ❌ (service-to-service) | ❌ | ❌ |
| `GET /analytics/worker-dashboard` | ✅ Own only | ❌ | ❌ |
| `GET /analytics/city-median` | ✅ | ❌ | ❌ |
| `GET /analytics/advocate-panel` | ❌ | ❌ | ✅ |
| `GET /analytics/vulnerability-flags` | ❌ | ❌ | ✅ |
| `POST /grievances` | ✅ | ❌ | ❌ |
| `GET /grievances` | ✅ Own only | ❌ | ✅ All |
| `POST /grievances/clusters` | ❌ | ❌ | ✅ |
| `PATCH /grievances/{id}/status` | ❌ | ❌ | ✅ |
| `POST /certificate/generate` | ✅ Own only | ❌ | ❌ |

### 8.3 Cross-Worker Access Prevention

```python
# FastAPI dependency — used in Earnings Service
async def get_own_record(
    record_id: UUID,
    current_user: UserClaims = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> EarningsRecord:
    record = await db.get(EarningsRecord, record_id)
    if record is None:
        raise HTTPException(status_code=403)   # 403, NOT 404
    if record.worker_id != current_user.sub:
        raise HTTPException(status_code=403)   # 403, NOT 404
    return record
```

**Critical:** returning 403 (not 404) prevents an attacker from enumerating which record IDs exist.

---

## 9. File Storage Architecture

### 9.1 v1 Design (Local Disk)

```
earnings-service/
└── uploads/
    └── screenshots/
        └── {worker_id}/          ← UUID directory — not guessable
            └── {record_id}.{ext} ← UUID filename
```

**Access pattern:** files are never served directly by the web server. The only access path is:

```
GET /api/earnings/{record_id}/screenshot
→ Earnings Service validates JWT + ownership
→ Returns file as streaming response with Content-Disposition: inline
→ Sets Content-Security-Policy: default-src 'none' on the response
```

**Accepted MIME types (validated server-side):**
- `image/jpeg`
- `image/png`
- `image/webp`

**File size limit:** 5 MB enforced by FastAPI `UploadFile` max-size middleware.

**File naming:** `{record_id}.{extension}` — UUID-based, non-guessable, one file per record (overwrite on re-upload).

### 9.2 v2 Migration Path (Cloud Storage)

In v2, `screenshot_path` will store an S3/R2 object key. The Earnings Service will generate presigned URLs (15-minute expiry) instead of streaming the file. No database schema change is required.

---

## 10. Anomaly Detection Logic

### 10.1 Detector 1: Deduction Rate Spike (Z-Score)

**Input:** all earnings records for a worker on a specific platform  
**Threshold:** Z-score ≥ 2.0 standard deviations  
**Minimum records required:** 5 (below 5, insufficient baseline; return no flag)

```python
import numpy as np
from scipy import stats

def detect_deduction_spike(records: list[EarningsRecord]) -> AnomalyFlag | None:
    if len(records) < 5:
        return None

    rates = np.array([r.deduction_rate for r in records])
    latest_rate = rates[-1]
    historical = rates[:-1]

    if historical.std() == 0:
        return None  # No variance — cannot compute Z-score

    z_score = (latest_rate - historical.mean()) / historical.std()

    if z_score < 2.0:
        return None

    severity = "high" if z_score >= 3.0 else "medium" if z_score >= 2.5 else "low"
    pct_avg = round(historical.mean() * 100, 1)
    pct_latest = round(latest_rate * 100, 1)

    return AnomalyFlag(
        flag_type="deduction_spike",
        severity=severity,
        explanation=(
            f"Your deduction rate on {records[-1].platform} jumped from an average of "
            f"{pct_avg}% to {pct_latest}% on {records[-1].shift_date}. "
            f"This is {round(z_score, 1)} standard deviations above your historical average."
        ),
        affected_record_ids=[str(records[-1].id)]
    )
```

### 10.2 Detector 2: Month-on-Month Income Drop

**Input:** all earnings records for a worker (all platforms)  
**Threshold:** MoM net income drop ≥ 30%  
**Minimum:** current month has at least 1 record, previous month has at least 1 record

```python
from collections import defaultdict
from datetime import date

def detect_income_drop(records: list[EarningsRecord]) -> AnomalyFlag | None:
    monthly = defaultdict(float)
    monthly_ids = defaultdict(list)

    for r in records:
        key = (r.shift_date.year, r.shift_date.month)
        monthly[key] += float(r.net_received)
        monthly_ids[key].append(str(r.id))

    if len(monthly) < 2:
        return None

    sorted_months = sorted(monthly.keys())
    prev_key = sorted_months[-2]
    curr_key = sorted_months[-1]

    prev_income = monthly[prev_key]
    curr_income = monthly[curr_key]

    if prev_income == 0:
        return None

    drop_pct = (prev_income - curr_income) / prev_income

    if drop_pct < 0.30:
        return None

    severity = "high" if drop_pct >= 0.50 else "medium"
    prev_label = date(prev_key[0], prev_key[1], 1).strftime("%B %Y")
    curr_label = date(curr_key[0], curr_key[1], 1).strftime("%B %Y")

    return AnomalyFlag(
        flag_type="income_drop",
        severity=severity,
        explanation=(
            f"Your net income dropped by {round(drop_pct * 100, 1)}% from "
            f"{prev_label} (PKR {prev_income:,.0f}) to "
            f"{curr_label} (PKR {curr_income:,.0f})."
        ),
        affected_record_ids=monthly_ids[curr_key]
    )
```

### 10.3 `POST /detect` Request / Response Contract

**Request:**
```json
{
  "worker_id": "3f47a1c2-...",
  "records": [
    {
      "id": "9b2e4d11-...",
      "platform": "Careem",
      "shift_date": "2026-03-15",
      "gross_earned": 4500.00,
      "deductions": 1395.00,
      "net_received": 3105.00,
      "deduction_rate": 0.3100
    }
  ]
}
```

**Response:**
```json
{
  "worker_id": "3f47a1c2-...",
  "flags": [
    {
      "type": "deduction_spike",
      "severity": "high",
      "explanation": "Your deduction rate on Careem jumped from an average of 19.0% to 31.0% on 2026-03-15. This is 2.4 standard deviations above your historical average.",
      "affected_record_ids": ["9b2e4d11-..."]
    }
  ],
  "records_analysed": 11,
  "analysed_at": "2026-03-15T14:23:01Z"
}
```

---

## 11. Analytics Privacy Architecture

### 11.1 K-Anonymity Enforcement

The Analytics Service enforces k-anonymity at the **SQL query level**, not post-query in Python. This means suppression happens before any data leaves the database:

```sql
-- Income distribution by city zone
-- Only returns zones with >= 5 workers (k=5)
SELECT
    u.city_zone                             AS zone,
    COUNT(DISTINCT u.id)                    AS worker_count,
    PERCENTILE_CONT(0.5) WITHIN GROUP
        (ORDER BY er.net_received)          AS median_net_income,
    AVG(er.deduction_rate)                  AS avg_deduction_rate
FROM earnings_records er
JOIN users u ON er.worker_id = u.id
WHERE
    er.shift_date >= :date_from
    AND er.shift_date <= :date_to
    AND er.verification_status = 'verified'
GROUP BY u.city_zone
HAVING COUNT(DISTINCT u.id) >= 5           -- k-anonymity threshold
ORDER BY median_net_income DESC;
```

Zones with fewer than 5 workers are **absent from the result set** — they are not returned even as suppressed rows to the application layer. The application layer adds the suppressed message only for zones explicitly requested by the client that are missing from results.

### 11.2 Vulnerability Flag Query

Returns aggregate counts — never individual worker identity:

```sql
-- Workers with MoM income drop > 20%
-- Returns: platform, zone, count — never worker_id or name
WITH monthly_income AS (
    SELECT
        er.worker_id,
        u.city_zone,
        u.platform_primary,
        DATE_TRUNC('month', er.shift_date)  AS income_month,
        SUM(er.net_received)                AS monthly_net
    FROM earnings_records er
    JOIN users u ON er.worker_id = u.id
    GROUP BY er.worker_id, u.city_zone, u.platform_primary, DATE_TRUNC('month', er.shift_date)
),
mom_comparison AS (
    SELECT
        worker_id,
        city_zone,
        platform_primary,
        income_month,
        monthly_net,
        LAG(monthly_net) OVER (
            PARTITION BY worker_id ORDER BY income_month
        ) AS prev_month_net
    FROM monthly_income
),
flagged AS (
    SELECT worker_id, city_zone, platform_primary
    FROM mom_comparison
    WHERE
        prev_month_net IS NOT NULL
        AND prev_month_net > 0
        AND (prev_month_net - monthly_net) / prev_month_net > 0.20
        AND income_month = DATE_TRUNC('month', CURRENT_DATE)
)
SELECT
    platform_primary    AS platform,
    city_zone           AS zone,
    COUNT(*)            AS vulnerable_worker_count
FROM flagged
GROUP BY platform_primary, city_zone
HAVING COUNT(*) >= 3                        -- minimum to avoid individual inference
ORDER BY vulnerable_worker_count DESC;
```

### 11.3 What the Analytics Service API Never Returns

The following fields must **never** appear in any Analytics Service API response. This is enforced by Pydantic response models that explicitly exclude them — the ORM models may contain these fields, but the response schemas do not:

- `worker_id`, `user_id`, any UUID identifying an individual
- `email`, `full_name`, `phone`
- `screenshot_path`
- Any record-level earnings figure (only aggregates: sum, avg, median, count)

---

## 12. Environment & Port Map

### 12.1 Port Assignments

| Service | Port | Start command |
|---|---|---|
| React Frontend | 5173 | `npm run dev` |
| Auth Service | 8001 | `uvicorn main:app --reload --port 8001` |
| Earnings Service | 8002 | `uvicorn main:app --reload --port 8002` |
| Anomaly Service | 8003 | `uvicorn main:app --reload --port 8003` |
| Grievance Service | 8004 | `npm run dev` |
| Analytics Service | 8005 | `uvicorn main:app --reload --port 8005` |
| Certificate Service | 8006 | `uvicorn main:app --reload --port 8006` |
| PostgreSQL (main) | 5432 | `pg_ctl start` or system service |
| PostgreSQL (grievance) | 5433 | `pg_ctl -D /data/grievance start` |

### 12.2 Environment Variables

#### All Python FastAPI Services (common)

```env
DATABASE_URL=postgresql+asyncpg://fairgig:secret@localhost:5432/fairgig_main
AUTH_JWKS_URL=http://localhost:8001/api/auth/.well-known/jwks.json
INTERNAL_SECRET=change-this-in-production-32-chars-min
ENVIRONMENT=development
LOG_LEVEL=INFO
```

#### Auth Service (additional)

```env
AUTH_PRIVATE_KEY_PATH=./keys/private.pem
AUTH_PUBLIC_KEY_PATH=./keys/public.pem
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
BCRYPT_ROUNDS=12
JWT_ISSUER=fairgig-auth
```

#### Earnings Service (additional)

```env
UPLOAD_DIR=./uploads/screenshots
MAX_UPLOAD_SIZE_MB=5
ANOMALY_SERVICE_URL=http://localhost:8003
CSV_MAX_ROWS=500
CSV_MAX_SIZE_MB=2
```

#### Grievance Service (Node)

```env
DATABASE_URL=postgresql://fairgig:secret@localhost:5433/fairgig_grievance
AUTH_JWKS_URL=http://localhost:8001/api/auth/.well-known/jwks.json
INTERNAL_SECRET=change-this-in-production-32-chars-min
PORT=8004
NODE_ENV=development
```

#### Analytics Service (additional)

```env
DATABASE_URL=postgresql+asyncpg://analytics_reader:readonly@localhost:5432/fairgig_main
GRIEVANCE_SERVICE_URL=http://localhost:8004
K_ANONYMITY_MIN=5
VULNERABILITY_MIN_GROUP=3
```

#### Certificate Service (additional)

```env
EARNINGS_SERVICE_URL=http://localhost:8002
INTERNAL_SECRET=change-this-in-production-32-chars-min
```

---

## 13. API Contract Reference

### 13.1 Auth Service `:8001`

| Method | Path | Auth | Request Body | Response | Description |
|---|---|---|---|---|---|
| `POST` | `/api/auth/register` | None | `{ email, password, full_name, role, city_zone?, platform_primary?, worker_category? }` | `{ user, access_token }` + cookie | Register new user |
| `POST` | `/api/auth/login` | None | `{ email, password }` | `{ user, access_token }` + cookie | Login |
| `POST` | `/api/auth/refresh` | Cookie | — | `{ access_token }` | Refresh access token |
| `POST` | `/api/auth/logout` | Bearer | — | `{ message }` | Revoke refresh token |
| `GET` | `/api/auth/.well-known/jwks.json` | None | — | `{ keys: [...] }` | Public key for JWT verification |

### 13.2 Earnings Service `:8002`

| Method | Path | Auth | Request Body / Params | Response | Description |
|---|---|---|---|---|---|
| `POST` | `/api/earnings/shifts` | Bearer (worker) | `{ platform, shift_date, hours_worked, gross_earned, deductions, net_received }` | `{ record }` | Log a shift |
| `GET` | `/api/earnings/shifts` | Bearer (worker) | `?from=&to=&page=&limit=` | `{ records, total }` | Worker's own shifts |
| `GET` | `/api/earnings/shifts/{id}` | Bearer (worker) | — | `{ record }` | Single shift |
| `PUT` | `/api/earnings/shifts/{id}` | Bearer (worker) | Partial shift fields | `{ record }` | Edit shift (only if unverified) |
| `DELETE` | `/api/earnings/shifts/{id}` | Bearer (worker) | — | `204` | Delete shift (only if unverified) |
| `POST` | `/api/earnings/import` | Bearer (worker) | `multipart: file (CSV)` | `{ imported, rejected, errors }` | Bulk CSV import |
| `POST` | `/api/earnings/shifts/{id}/screenshot` | Bearer (worker) | `multipart: file (image)` | `{ record }` | Upload screenshot |
| `GET` | `/api/earnings/shifts/{id}/screenshot` | Bearer (worker\|verifier) | — | `image/*` stream | Retrieve screenshot |
| `GET` | `/api/earnings/verification-queue` | Bearer (verifier) | `?page=&limit=` | `{ records, total }` | Pending verification records |
| `PATCH` | `/api/earnings/shifts/{id}/verify` | Bearer (verifier) | `{ action: confirm\|flag\|unverifiable, note? }` | `{ record }` | Verify a record |
| `GET` | `/internal/earnings/verified` | Internal secret | `?worker_id=&from=&to=` | `{ records }` | Certificate service only |

### 13.3 Anomaly Service `:8003`

| Method | Path | Auth | Request Body | Response | Description |
|---|---|---|---|---|---|
| `POST` | `/api/anomaly/detect` | None (judge-callable) | `{ worker_id, records: [...] }` | `{ flags, records_analysed, analysed_at }` | Run anomaly detection |
| `GET` | `/api/anomaly/flags/{worker_id}` | Bearer (worker\|verifier) | — | `{ flags }` | Get stored flags for worker |
| `PATCH` | `/api/anomaly/flags/{id}/dismiss` | Bearer (worker) | — | `{ flag }` | Dismiss a flag |

### 13.4 Grievance Service `:8004`

| Method | Path | Auth | Request Body | Response | Description |
|---|---|---|---|---|---|
| `POST` | `/api/grievance/complaints` | Bearer (worker) | `{ platform, category, description }` | `{ complaint }` | Post complaint |
| `GET` | `/api/grievance/complaints` | Bearer (worker\|advocate) | `?status=&page=&limit=` | `{ complaints, total }` | List complaints |
| `GET` | `/api/grievance/complaints/{id}` | Bearer (worker\|advocate) | — | `{ complaint }` | Single complaint |
| `PATCH` | `/api/grievance/complaints/{id}/status` | Bearer (advocate) | `{ status }` | `{ complaint }` | Change status |
| `POST` | `/api/grievance/clusters` | Bearer (advocate) | `{ label, complaint_ids }` | `{ cluster }` | Create cluster |
| `GET` | `/api/grievance/clusters` | Bearer (advocate) | — | `{ clusters }` | List clusters |
| `PATCH` | `/api/grievance/clusters/{id}` | Bearer (advocate) | `{ complaint_ids?, status?, label? }` | `{ cluster }` | Update cluster |
| `GET` | `/internal/complaints/category-counts` | Internal secret | `?since=` | `{ counts }` | Analytics service only |

### 13.5 Analytics Service `:8005`

| Method | Path | Auth | Params | Response | Description |
|---|---|---|---|---|---|
| `GET` | `/api/analytics/worker/dashboard` | Bearer (worker) | `?from=&to=` | `{ weekly_trend, hourly_rate, platform_commission }` | Worker dashboard KPIs |
| `GET` | `/api/analytics/worker/city-median` | Bearer (worker) | `?zone=&category=` | `{ median_net, worker_count, zone }` | City-wide median |
| `GET` | `/api/analytics/advocate/commission-trend` | Bearer (advocate) | `?months=12` | `{ trend: [{platform, month, avg_rate, count}] }` | Platform commission trends |
| `GET` | `/api/analytics/advocate/zone-distribution` | Bearer (advocate) | `?from=&to=` | `{ zones: [{zone, city, median_net, worker_count}] }` | Income by zone |
| `GET` | `/api/analytics/advocate/complaint-categories` | Bearer (advocate) | `?since=` | `{ categories: [{category, count}] }` | Top complaint categories |
| `GET` | `/api/analytics/advocate/vulnerability-flags` | Bearer (advocate) | — | `{ total, by_platform, by_zone }` | Vulnerability flags (counts) |
| `GET` | `/api/analytics/advocate/export` | Bearer (advocate) | `?type=vulnerability` | CSV file | Export advocate report |

### 13.6 Certificate Service `:8006`

| Method | Path | Auth | Request Body | Response | Description |
|---|---|---|---|---|---|
| `POST` | `/api/certificate/generate` | Bearer (worker) | `{ date_from, date_to }` | `text/html` | Generate income certificate |
| `GET` | `/api/certificate/preview/{reference}` | Bearer (worker) | — | `text/html` | Re-fetch previously generated cert |

---

## 14. Security Hardening Checklist

### 14.1 Transport & Headers

- [ ] All cookies: `HttpOnly; Secure; SameSite=Strict`
- [ ] CORS: explicit allow-list; no wildcard `*` in production
- [ ] Content-Security-Policy header on all HTML responses (certificate renderer)
- [ ] `X-Content-Type-Options: nosniff` on all responses
- [ ] `X-Frame-Options: DENY` on all responses
- [ ] `Referrer-Policy: no-referrer` on all responses
- [ ] HTTPS enforced in production (HTTP → HTTPS redirect at NGINX)

### 14.2 Authentication

- [ ] bcrypt cost factor = 12 (enforced in code, not just documentation)
- [ ] RS256 JWT — private key never leaves Auth Service process
- [ ] Access token: 15-minute TTL
- [ ] Refresh token: 7-day TTL, stored in HttpOnly cookie
- [ ] JTI blocklist checked on every refresh
- [ ] Expired blocklist entries purged daily
- [ ] JWKS cache refreshes every 24 hours or on kid mismatch
- [ ] Login endpoint rate-limited: max 10 attempts per IP per 15 minutes

### 14.3 Input Validation

- [ ] All Pydantic models use strict types (no `Any`)
- [ ] Financial fields: `Decimal` type with `ge=0` constraint
- [ ] Date fields: `date` type with `le=date.today()` validator
- [ ] String fields: explicit `max_length` on all Pydantic models
- [ ] File uploads: MIME type validated server-side (not just extension)
- [ ] File uploads: max 5 MB enforced before writing to disk
- [ ] CSV: max 500 rows, max 2 MB, UTF-8 encoding enforced
- [ ] Grievance description: max 500 characters enforced at DB and API level

### 14.4 Data Access

- [ ] Workers return 403 (not 404) when accessing other workers' records
- [ ] Analytics Service uses a read-only `analytics_reader` DB role
- [ ] Screenshot files served only through authenticated API — not via static file path
- [ ] `INTERNAL_SECRET` header required on all inter-service internal endpoints
- [ ] Internal endpoints not exposed through the public NGINX proxy

### 14.5 Injection Prevention

- [ ] All database queries use parameterised statements (SQLAlchemy ORM / Prisma)
- [ ] No raw SQL with string interpolation anywhere in codebase
- [ ] HTML certificate output: all user data escaped via Jinja2 `{{ value }}` (auto-escaped)
- [ ] CSV import: no dynamic SQL from CSV cell values

---

## 15. Seeding Strategy

### 15.1 Seed Goals

The seed must satisfy these specific competition requirements:
- City-wide median comparison widget uses real aggregate data (not hardcoded)
- Advocate analytics panel renders all 4 KPI widgets with meaningful data
- Anomaly service can flag deduction spikes on a test worker's data
- k-anonymity threshold (k=5) is met for at least 5 city zones

### 15.2 Seed Data Targets

| Entity | Count | Notes |
|---|---|---|
| `city_zones` | 11 | Static reference data (listed in Section 4.1) |
| `users` (workers) | 120 | 40 per city, spread across zones, categories |
| `users` (verifiers) | 3 | 1 per city |
| `users` (advocates) | 2 | — |
| `earnings_records` | ~3,600 | 30 records per worker, spanning Jan–Apr 2026 |
| `anomaly_flags` | ~40 | Generated by running seed through Anomaly Service |
| `complaints` | 60 | 20 per platform: Careem, Uber, Bykea |
| `clusters` | 6 | 2 per platform |

### 15.3 Anomaly Test Worker

One worker is seeded with a deliberate deduction rate spike for judge testing:

```python
# Worker: test_anomaly@fairgig.com / password: TestAnomaly@2026
# Platform: Careem
# Records 1–9: deduction_rate ~ 0.18–0.20 (normal)
# Record 10: deduction_rate = 0.31 (spike — Z-score will be ~2.4)
# Also seeded with Feb income = PKR 45,000, March income = PKR 28,000 (38% drop)
```

This worker's credentials and the direct `POST /detect` payload are documented in `anomaly-service/README.md`.

### 15.4 Seed Execution

```bash
# From repo root:
cd fairgig_main_db && python seed.py          # seeds main DB
cd ../grievance-service && npx prisma db seed  # seeds grievance DB
```

---

## 16. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 2026 | FairGig Engineering Team | Initial release. Full TAD covering tech stack, 6-service architecture, complete DDL, ERD, state management, API flows, auth design, anomaly logic, analytics privacy, and security checklist. |

---

*— End of Document —*

*FairGig TAD v1.0 | SOFTEC 2026 | FairGig Engineering*
