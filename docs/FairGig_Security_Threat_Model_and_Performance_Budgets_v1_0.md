# FairGig — Security Threat Model & Performance Budgets
## Document 3 — v1.0

| Field | Value |
|---|---|
| Version | 1.0 — Initial Release |
| Date | April 2026 |
| Companion Documents | PRD v1.0 · TAD v1.0 |
| Competition | SOFTEC 2026 — Web Dev Track |
| Classification | **Engineering-Confidential** |
| Status | **APPROVED FOR DEVELOPMENT** |

---

## Table of Contents

1. [Document Purpose & Scope](#1-document-purpose--scope)
2. [System Attack Surface Summary](#2-system-attack-surface-summary)
3. [OWASP Top 10 — FairGig-Specific Threat Analysis](#3-owasp-top-10--fairgig-specific-threat-analysis)
4. [Feature-Specific Threat Vectors](#4-feature-specific-threat-vectors)
   - 4.1 Authentication & JWT System
   - 4.2 Screenshot Upload & File Serving
   - 4.3 CSV Bulk Import
   - 4.4 Anomaly Detection Endpoint
   - 4.5 Grievance Public Board
   - 4.6 Analytics & Privacy (k-Anonymity)
   - 4.7 Income Certificate Renderer
   - 4.8 Inter-Service Internal Endpoints
5. [Trust Boundary Map](#5-trust-boundary-map)
6. [Residual Risk Register](#6-residual-risk-register)
7. [Performance Budgets](#7-performance-budgets)
   - 7.1 API Response Time Budgets (Per Service)
   - 7.2 Frontend Performance Budgets (Lighthouse & Web Vitals)
   - 7.3 Bundle Size Budgets
   - 7.4 Database Query Budgets
   - 7.5 File & Upload Budgets
   - 7.6 Anomaly Detection Throughput Budget
   - 7.7 Budget Enforcement Strategy
8. [Revision History](#8-revision-history)

---

## 1. Document Purpose & Scope

This document constitutes the formal Security Threat Model and Performance Budget specification for FairGig v1.0. It is scoped to the exact architecture described in TAD v1.0: six independent microservices (Auth, Earnings, Anomaly, Grievance, Analytics, Certificate), two PostgreSQL databases, a React/Vite SPA frontend, and an NGINX reverse proxy.

**Threat Model Methodology:** STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) applied per attack surface, cross-referenced against OWASP Top 10 (2021). Each threat entry contains: the specific attack vector for FairGig's exact feature set, the concrete mitigation strategy with implementation detail, the residual risk level after mitigation, and the owning service.

**Performance Budget Methodology:** Budgets are set as hard limits, not aspirational targets. Exceeding a budget constitutes a bug. Each budget entry specifies the metric, the hard limit, the measurement tool, and the enforcement point (CI gate, runtime check, or design-time constraint).

**What this document does NOT cover:** Physical security, vendor security (PostgreSQL CVEs, Python CVEs — tracked separately), GDPR automated tooling (explicitly out of scope per PRD v1.0 §7), and social engineering attacks against human operators.

---

## 2. System Attack Surface Summary

The following table enumerates every external-facing entry point into FairGig. Each row is a candidate attack surface and is analysed in depth in Sections 3 and 4.

| Surface ID | Entry Point | Protocol | Exposed To | Trusts | Key Data In Transit |
|---|---|---|---|---|---|
| S-01 | `POST /api/auth/register` | HTTPS/HTTP | Anonymous public | Nothing | Email, password (plaintext in transit → hashed server-side) |
| S-02 | `POST /api/auth/login` | HTTPS/HTTP | Anonymous public | Nothing | Email, password |
| S-03 | `POST /api/auth/refresh` | HTTPS/HTTP | Browser (cookie) | HttpOnly cookie | Refresh token |
| S-04 | `POST /api/earnings/` | HTTPS/HTTP | Authenticated worker | Valid JWT | Financial records (PKR amounts) |
| S-05 | `POST /api/earnings/upload-screenshot` | HTTPS/HTTP | Authenticated worker | Valid JWT | Binary image file (≤ 5 MB) |
| S-06 | `GET /api/earnings/screenshot/{id}` | HTTPS/HTTP | Authenticated worker/verifier | Valid JWT + ownership | Binary image file |
| S-07 | `POST /api/earnings/import-csv` | HTTPS/HTTP | Authenticated worker | Valid JWT | CSV file (≤ 2 MB) |
| S-08 | `POST /api/anomaly/detect` | HTTPS/HTTP | Public (judge-facing, no auth) | Nothing | Earnings history payload |
| S-09 | `POST /api/grievance/complaints` | HTTPS/HTTP | Authenticated worker | Valid JWT | Free-text description (≤ 500 chars) |
| S-10 | `GET /api/grievance/complaints` | HTTPS/HTTP | Authenticated worker/advocate | Valid JWT | Grievance list |
| S-11 | `GET /api/analytics/advocate/*` | HTTPS/HTTP | Authenticated advocate | Valid JWT + role=advocate | Aggregate statistics |
| S-12 | `POST /api/certificate/generate` | HTTPS/HTTP | Authenticated worker | Valid JWT + ownership | Rendered HTML (income data) |
| S-13 | `GET /api/auth/jwks` (JWKS endpoint) | HTTPS/HTTP | All backend services (internal) | Nothing | Public RSA key |
| S-14 | `GET /internal/complaints/category-counts` | Internal network | Analytics Service only | Internal secret header | Complaint aggregates |
| S-15 | Static frontend bundle | HTTPS/HTTP | Anonymous public | Nothing | JS/CSS/HTML assets |
| S-16 | NGINX reverse proxy routing layer | HTTPS | All above | TLS certificate | All of the above |

**Critical observation:** S-08 (`POST /api/anomaly/detect`) is intentionally unauthenticated per the competition spec ("judges must be able to call it directly"). This is the highest-risk surface in the system and receives dedicated mitigations in §4.4.

---

## 3. OWASP Top 10 — FairGig-Specific Threat Analysis

### A01:2021 — Broken Access Control

**Risk in FairGig:** Three role types (worker, verifier, advocate) operate on overlapping data. A worker who obtains an advocate-level JWT — or escalates their role claim — gains access to aggregate worker data, the verification queue, complaint clusters, and CSV exports. Additionally, cross-worker data access (Worker A reading Worker B's earnings) is a first-class threat given the financial sensitivity of the data.

**Specific Attack Vectors:**
- A worker sends a valid worker JWT to `GET /api/analytics/advocate/vulnerability-flags` expecting a 403 but exploiting a missing role check.
- A worker crafts a request to `GET /api/earnings/{id}` with another worker's UUID (guessable if sequential — but UUIDs v4 mitigate this).
- A verifier calls `PATCH /api/grievance/clusters/{id}` (advocate-only) by manipulating the request with their own valid token.
- Role claim tampering: the JWT payload's `role` field is mutated and re-signed with a forged key.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Role enforcement on every endpoint | Every FastAPI router uses a `Depends(require_role(["advocate"]))` dependency injected at route decoration, not at the handler body. Forgetting to add it to the handler body is a common bug; the dependency pattern makes it impossible to register a route without explicit role declaration. | Auth middleware |
| RS256 JWT — role claim is signed | The `role` claim is part of the JWT payload signed with the Auth Service's RSA private key. No other service holds the private key. Mutation of the role claim invalidates the signature. Verification uses `python-jose` with `algorithms=["RS256"]` and explicit `audience` check. | All services |
| UUID v4 primary keys | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` on all tables prevents sequential enumeration. A worker cannot guess another worker's record UUID. | PostgreSQL schema |
| Cross-worker 403, not 404 | When a worker requests `GET /api/earnings/{id}` for a record that exists but belongs to another worker, the service returns `HTTP 403` — not 404. Returning 404 would leak information about record existence. Implementation: ownership check occurs BEFORE the "record exists" check in the query path. | Earnings Service |
| Read-only DB role for Analytics | The Analytics Service connects with a `analytics_reader` PostgreSQL role that has only `SELECT` privileges. Even if the service is fully compromised, it cannot write, delete, or alter earnings records. | PostgreSQL GRANT |

**Residual Risk:** LOW. RS256 + dependency injection + UUID PKs collectively close the primary vectors. The one residual concern is developer error in adding the role dependency — addressed by code review checklist.

---

### A02:2021 — Cryptographic Failures

**Risk in FairGig:** Financial earnings data, identity data (email, full name), and income certificates are high-value targets. Weak cryptography on passwords, tokens, or transport would expose worker financial records to any network observer or database dump attacker.

**Specific Attack Vectors:**
- Password stored as MD5/SHA-1 hash — offline cracking trivial with GPU rigs.
- JWT signed with `HS256` and a weak shared secret — any service holding the secret can forge tokens.
- Refresh token transmitted without `Secure` cookie flag — intercepted over HTTP in dev environments that were accidentally promoted to production.
- Access token stored in `localStorage` — readable by any XSS payload.
- Screenshot files served at a guessable static URL — `GET /uploads/screenshots/{worker_id}/{filename}` without authentication.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| bcrypt cost factor 12 | `passlib.hash.bcrypt.using(rounds=12).hash(password)` — produces ~250ms hash time on commodity hardware, making offline dictionary attacks economically infeasible. Cost factor is hardcoded, not configurable via environment variable, to prevent accidental downgrade. | Auth Service `security.py` |
| RS256 asymmetric JWT | Private key generated as 2048-bit RSA, stored only in the Auth Service process environment (`AUTH_PRIVATE_KEY` env var). Public key served at `GET /.well-known/jwks.json`. All other services verify-only. A compromised Earnings Service cannot forge a token. | Auth Service |
| Access token in memory only | Access token is stored in Zustand store (JavaScript memory). It is never written to `localStorage`, `sessionStorage`, or any cookie. It is lost on page refresh — the silent refresh interceptor re-acquires it via the HttpOnly refresh token cookie. | Frontend `auth.store.ts` |
| HttpOnly + Secure + SameSite=Strict cookie | Refresh token cookie is set with all three attributes. `HttpOnly` prevents JavaScript access. `Secure` requires HTTPS. `SameSite=Strict` prevents the cookie from being sent on cross-site requests (CSRF mitigation). | Auth Service response |
| Screenshot files behind auth endpoint | `GET /api/earnings/screenshot/{record_id}` validates the JWT, verifies the requesting user is the record owner or a verifier, then streams the file from disk. The `/uploads/` directory is NOT served as a static path by NGINX. | Earnings Service + NGINX config |
| TLS in production | NGINX is configured with `ssl_protocols TLSv1.2 TLSv1.3;` and `ssl_prefer_server_ciphers on;` with a modern cipher suite. HTTP on port 80 returns `301` to HTTPS. | NGINX `nginx.conf` |

**Residual Risk:** LOW. The v1 gap is that local dev runs HTTP (no TLS). This is acceptable for a competition deliverable but must not be promoted to any external-facing environment.

---

### A03:2021 — Injection

**Risk in FairGig:** FairGig has four high-risk injection surfaces: the grievance description field (free text, rendered on a public board), the CSV import (cell values that could contain formula injection or SQL fragments), the Jinja2 income certificate template (user data rendered as HTML), and any raw SQL path in the analytics service.

**Specific Attack Vectors:**
- **SQL Injection:** A malicious worker submits `platform = "Careem'; DROP TABLE earnings_records; --"` in the earnings form. If the service uses string interpolation in SQL, the table is dropped.
- **XSS via grievance board:** A worker submits `description = "<script>document.cookie='stolen='+document.cookie</script>"`. If stored and rendered without escaping, this executes in any advocate's browser viewing the board.
- **XSS via certificate:** The worker's `full_name` contains `<img src=x onerror=alert(1)>`. If the Jinja2 template uses `{{ name | safe }}`, this executes in the browser.
- **CSV formula injection:** A CSV cell contains `=HYPERLINK("http://evil.com/","click")`. When an analyst opens the exported CSV in Excel, the formula executes.
- **Path traversal via screenshot filename:** Uploaded file is named `../../etc/passwd`. If the server constructs the storage path with the original filename, a traversal occurs.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Parameterised queries only (SQLAlchemy ORM) | All Python services use SQLAlchemy 2.x ORM with bound parameters. Zero raw SQL with string interpolation is permitted. Code review rule: `session.execute(text("..."))` with un-bound parameters is a blocking finding. | All Python services |
| Parameterised queries only (Prisma) | Grievance Service uses Prisma's generated query builder. All dynamic values are passed as Prisma query arguments, never concatenated. | Grievance Service |
| Jinja2 auto-escaping (ON by default) | Certificate Renderer's Jinja2 `Environment` is instantiated with `autoescape=True` (the default for HTML templates). All `{{ variable }}` expressions are HTML-entity-escaped. `| safe` filter is prohibited in the certificate template — enforced by code review. | Certificate Service `main.py` |
| DOMPurify sanitisation on grievance board | On the React frontend, grievance descriptions fetched from the API are rendered through `DOMPurify.sanitize()` before being set as `innerHTML`. The backend also strips HTML tags server-side using `bleach.clean(description, tags=[], strip=True)` before persistence, providing defence in depth. | Frontend + Grievance Service |
| Server-side filename sanitisation | Screenshot upload endpoint extracts only the file extension from the original filename. Storage path is constructed as `/{worker_uuid}/{uuid4()}.{ext}` — the original filename is discarded entirely. No traversal possible. | Earnings Service `earnings.py` |
| CSV cell prefix stripping | CSV import strips leading `=`, `+`, `-`, `@` from all string cells before validation. These are the formula injection trigger characters in Excel/LibreOffice. Numeric cells are validated as `Decimal` type — string values in numeric columns are rejected. | Earnings Service `csv_parser.py` |

**Residual Risk:** LOW. Defence-in-depth (ORM + Pydantic + DOMPurify) means a bypass of one layer is not sufficient.

---

### A04:2021 — Insecure Design

**Risk in FairGig:** Design-level vulnerabilities that cannot be patched later. The highest-risk design decision in FairGig is the unauthenticated `POST /api/anomaly/detect` endpoint (competition requirement). Secondary risks: cross-database worker ID referencing without FK constraints, and certificate generation that could leak another worker's data.

**Specific Attack Vectors:**
- **Anomaly endpoint abuse:** Anyone on the internet sends millions of requests to `/api/anomaly/detect` with large payloads, consuming CPU for Z-score computation.
- **Certificate data leak:** A malicious worker calls `POST /api/certificate/generate` with another worker's `worker_id` (if the certificate service doesn't validate ownership).
- **k-Anonymity bypass:** An advocate makes many narrow requests to the zone analytics endpoint, triangulating individual worker income via successive queries that narrow the zone/time/platform combination.
- **Grievance cross-DB ghost records:** A worker posts a complaint, then their account is deleted from `fairgig_main`. The complaint in `fairgig_grievance` now references a non-existent `workerId` with no FK to enforce deletion.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Anomaly endpoint rate limiting | NGINX upstream `limit_req_zone` applied specifically to `/api/anomaly/detect`: `limit_req_zone $binary_remote_addr zone=anomaly:10m rate=5r/m;` — 5 requests per minute per IP, burst=3. Exceeding returns `429 Too Many Requests`. | NGINX config |
| Anomaly payload size cap | `POST /api/anomaly/detect` enforces a maximum payload of 500 earnings records (matching the CSV import limit). Pydantic model: `records: List[EarningsRecord] = Field(..., max_items=500)`. | Anomaly Service schema |
| Certificate ownership enforcement | Certificate Renderer extracts `worker_id` from the verified JWT claims — it does NOT accept a `worker_id` parameter in the request body. The worker can only generate a certificate for themselves. | Certificate Service |
| k-Anonymity enforced at SQL level | The Analytics Service query uses `HAVING COUNT(DISTINCT w.id) >= 5`. Zones returning fewer than 5 distinct workers receive a `{"suppressed": true, "reason": "k_anonymity_threshold"}` response. This cannot be circumvented by a caller — the suppression is in the SQL, not post-processing. | Analytics Service SQL |
| Grievance soft-delete pattern | When a worker account is deleted from `fairgig_main`, the Grievance Service is notified via an authenticated internal call. The service sets `workerId` to a sentinel anonymous UUID (`00000000-0000-0000-0000-000000000000`) on the worker's complaints rather than cascading delete. Complaints retain advocacy value without identifying the worker. | Auth Service (deletion hook) + Grievance Service |

**Residual Risk:** MEDIUM on the anomaly endpoint (the unauthenticated design is a competition constraint, not a security choice). Rate limiting and payload capping reduce but do not eliminate DoS risk. Documented in the Residual Risk Register (§6).

---

### A05:2021 — Security Misconfiguration

**Risk in FairGig:** Six independently deployed services each need their own correct security configuration. Misconfiguration is the most likely failure mode in a multi-service system built under competition time pressure.

**Specific Attack Vectors:**
- CORS wildcard `*` left on any service allows a malicious site to make authenticated requests using the victim's cookies.
- Default FastAPI Swagger UI (`/docs`) left enabled in production exposes all API contracts and provides a live request playground.
- An internal endpoint (e.g., `/internal/complaints/category-counts`) accidentally exposed through NGINX proxy routing.
- Debug mode enabled (`DEBUG=True` in FastAPI or `NODE_ENV=development` in Node) in a production deployment.
- Default PostgreSQL superuser `postgres` used by application services instead of a least-privilege role.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Explicit CORS allow-list | Each FastAPI service: `CORSMiddleware(app, allow_origins=settings.ALLOWED_ORIGINS, ...)` where `ALLOWED_ORIGINS` is set from an environment variable. Default value is `["http://localhost:5173"]`. Wildcard is not a valid value — Pydantic Settings validator rejects `"*"`. | All services `config.py` |
| Swagger UI disabled in production | `FastAPI(docs_url=None, redoc_url=None)` when `settings.ENVIRONMENT == "production"`. In dev, Swagger is available. CI enforces `ENVIRONMENT=production` for any deployment build. | All FastAPI services `main.py` |
| Internal endpoints not routed through NGINX | The NGINX config contains no `location /internal/` block. Internal endpoints are only reachable from within the local process network (localhost:PORT). External requests to `/internal/` receive NGINX's default 404. | NGINX `nginx.conf` |
| Least-privilege database roles | Application uses `fairgig_app` role (INSERT, SELECT, UPDATE, DELETE on specific tables). Analytics uses `analytics_reader` (SELECT only). Neither role has `SUPERUSER`, `CREATEDB`, or `CREATEROLE`. Credentials are separate per service via environment variables. | PostgreSQL GRANT scripts |
| Security headers on all responses | NGINX adds: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Strict-Transport-Security: max-age=31536000; includeSubDomains` (production). Applied at the NGINX level so no service can accidentally omit them. | NGINX `nginx.conf` |
| `.env` files gitignored + `.env.example` committed | Each service has `.env.example` with placeholder values and documentation. `.env` is in `.gitignore`. CI fails if any `.env` file is detected in the commit. | `.gitignore` + CI pre-commit hook |

**Residual Risk:** LOW. The NGINX-level header injection means services cannot individually misconfigure headers. The primary residual risk is environment variable leakage in CI logs — mitigated by using CI secret masking.

---

### A06:2021 — Vulnerable and Outdated Components

**Risk in FairGig:** Six services across two languages (Python 3.12, Node.js 20 LTS) with multiple third-party dependencies. A CVE in FastAPI, SQLAlchemy, Pydantic, Express, or Prisma could expose the system.

**Mitigations:**

| Control | Implementation Detail |
|---|---|
| Pinned dependency versions | `requirements.txt` specifies exact versions (`fastapi==0.111.0`, not `fastapi>=0.111`). `package.json` uses exact versions in `dependencies` (no `^` or `~` for production deps). |
| `pip-audit` in CI | `pip-audit -r requirements.txt` runs on every PR. Any HIGH or CRITICAL CVE fails the build. |
| `npm audit` in CI | `npm audit --audit-level=high` runs on every PR for the Grievance Service. |
| Python 3.12 + Node 20 LTS | Both are current supported releases with active security patch cadence. |

**Residual Risk:** LOW for v1.0 competition scope. For production, a Dependabot or Renovate configuration is recommended.

---

### A07:2021 — Identification and Authentication Failures

**Risk in FairGig:** Credential stuffing against `/api/auth/login`, refresh token theft via HttpOnly cookie exfiltration (requires XSS to already be present), session fixation if JTI is not rotated on refresh, and brute-force on the bcrypt hash if the database is dumped.

**Specific Attack Vectors:**
- Automated credential stuffing: attacker has a list of 100,000 breached email/password pairs and attempts them all against `/api/auth/login`.
- A stolen refresh token (e.g., from a MITM on HTTP in dev) is used to mint new access tokens indefinitely.
- The token blocklist is not checked — a logged-out token can still be refreshed.
- A worker shares their login URL with someone; the session cookie persists.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Login rate limiting | NGINX: `limit_req_zone $binary_remote_addr zone=login:10m rate=10r/15m;` — 10 requests per IP per 15 minutes. Burst=5. After burst is exhausted, returns `429`. | NGINX config |
| JTI blocklist on every refresh | On `POST /api/auth/refresh`, the Auth Service: (1) decodes the refresh token, (2) checks the `jti` claim against the `token_blocklist` table, (3) if found, returns `401` and does NOT issue a new token. On successful refresh, the old JTI is inserted into the blocklist. This means each refresh token can be used exactly once. | Auth Service `auth.py` |
| Refresh token rotation | Every successful refresh call issues a NEW refresh token (new JTI, new expiry) in addition to a new access token. The old refresh token JTI is immediately blocklisted. | Auth Service |
| bcrypt + cost 12 | Even if the `users` table is dumped, cracking a single bcrypt-12 hash takes ~250ms per attempt. 1 billion attempts would take ~7,900 years on a single GPU. Cost factor is not configurable to prevent downgrade. | Auth Service |
| Access token TTL = 15 minutes | Stolen access tokens are self-expiring in 15 minutes. There is no mechanism to extend an access token's lifetime without a valid refresh token cookie. | JWT `exp` claim |
| `SameSite=Strict` CSRF protection | The refresh token cookie is not sent on any cross-origin request, including form-based CSRF attacks from third-party sites. | Auth Service cookie config |

**Residual Risk:** LOW. 2FA is explicitly out of scope per PRD v1.0 §7. Its absence represents a deliberate, documented design decision for v1.

---

### A08:2021 — Software and Data Integrity Failures

**Risk in FairGig:** Earnings records can be tampered with before or after verification. An anomaly flag that is dismissed could be re-created. The income certificate could be forged externally (reference number spoofing).

**Specific Attack Vectors:**
- A worker modifies a verified earnings record after verification (tampering with financial evidence).
- The certificate reference number `FG-{YEAR}-{WORKER_ID_HASH_6}-{DATE_RANGE_HASH_4}` is spoofed by generating a plausible reference for a different date range.
- A CSV import replaces existing verified records with lower values.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Immutable verified records | `PATCH /api/earnings/{id}` returns `HTTP 403` if `verification_status IN ('verified', 'discrepancy')`. Verified records are read-only. Only a verifier can change status from `verified` back to `pending` with a mandatory note. | Earnings Service |
| Certificate reference is deterministic and server-signed | The reference number `FG-{YEAR}-{WORKER_ID_HASH_6}-{DATE_RANGE_HASH_4}` is generated server-side using HMAC-SHA256 with a server secret: `HMAC(key=CERT_SECRET, msg=f"{worker_id}:{date_from}:{date_to}:{year}")`. A verifier querying the reference can recompute it and confirm authenticity. | Certificate Service `reference.py` |
| CSV import does not overwrite verified records | The CSV import endpoint skips any row where a record with the same `(worker_id, platform, shift_date)` already exists with `verification_status = 'verified'`. It logs a warning, processes remaining rows, and returns a summary of skipped rows. | Earnings Service `csv_parser.py` |

**Residual Risk:** LOW. Certificate forgery is significantly harder with HMAC signing. Verification of a certificate's authenticity is a v2 feature (public certificate verification endpoint).

---

### A09:2021 — Security Logging and Monitoring Failures

**Risk in FairGig:** Without audit logs, a successful attack leaves no forensic trail. Failed login attempts, cross-worker access attempts, and role escalation attempts must be logged to detect attacks in progress.

**Mitigations:**

| Event | Log Content | Log Level | Destination |
|---|---|---|---|
| Failed login attempt | `{timestamp, ip, email_hash (SHA-256), reason}` — email is hashed before logging to protect PII | WARN | Service stdout (structured JSON) |
| Successful login | `{timestamp, ip, user_id, role}` | INFO | Service stdout |
| JWT validation failure | `{timestamp, ip, endpoint, reason, token_fragment (first 8 chars)}` | WARN | Service stdout |
| Cross-worker access attempt | `{timestamp, requesting_user_id, requested_record_id, endpoint}` | ERROR | Service stdout |
| Role enforcement failure (403) | `{timestamp, user_id, role, endpoint_required_role}` | ERROR | Service stdout |
| File upload (MIME rejected) | `{timestamp, user_id, claimed_mime, actual_mime}` | WARN | Service stdout |
| Rate limit hit | Logged by NGINX at WARN level with IP | WARN | NGINX access log |
| Anomaly flag created | `{timestamp, worker_id, flag_type, severity}` | INFO | Service stdout |

All log entries use structured JSON format (`{"timestamp": "ISO8601", "level": "WARN", "event": "...", ...}`) to enable log aggregation tooling in v2.

**Residual Risk:** MEDIUM. v1.0 logs to stdout only — there is no centralised log aggregation, alerting, or SIEM. This is acceptable for a competition demo but not for production.

---

### A10:2021 — Server-Side Request Forgery (SSRF)

**Risk in FairGig:** The Certificate Renderer and Earnings Service make outbound HTTP calls to other internal services (Earnings Service calls Anomaly Service; Certificate Renderer calls Earnings Service). If an attacker can influence these outbound URLs, they can pivot to internal infrastructure.

**Specific Attack Vectors:**
- The Certificate Renderer constructs its outbound URL from a configuration variable. If that variable is somehow user-controllable (e.g., via a misconfigured environment override), an attacker routes the request to an internal metadata service (`http://169.254.169.254/`).
- The Earnings Service's `anomaly_client.py` constructs the anomaly endpoint URL. If the anomaly service URL is passed in user input rather than configuration, SSRF is possible.

**Mitigations:**

| Control | Implementation Detail | Enforced At |
|---|---|---|
| Hardcoded internal service URLs | All inter-service URLs are loaded from environment variables at startup and validated against an allowlist of `http://localhost:{PORT}` patterns. User input is never interpolated into URLs. The Pydantic Settings model validates: `ANOMALY_SERVICE_URL: AnyHttpUrl` and CI tests that the value matches `localhost` only. | All services `config.py` |
| No user-controlled URL parameters | No API endpoint accepts a URL, hostname, or IP address as a request parameter. The only external HTTP calls are to other services at hardcoded internal addresses. | Code review policy |
| Network egress restricted (production) | In production, the application network should have no egress except to the configured database hosts and inter-service addresses. This is an infrastructure-level control documented for v2 deployment. | Infrastructure (future) |

**Residual Risk:** LOW for v1.0. The application has no user-provided URL inputs. SSRF is a theoretical concern, not a practical one given the code structure.

---

## 4. Feature-Specific Threat Vectors

### 4.1 Authentication & JWT System

**Threat: JWT Algorithm Confusion (alg=none / HS256 downgrade)**

An attacker modifies the JWT header to `"alg": "none"` or `"alg": "HS256"` with the public key as the HMAC secret. Libraries that accept multiple algorithms are vulnerable.

**Mitigation:** Every service verifies JWTs with `algorithms=["RS256"]` — the list is a single-element constant. The library (`python-jose`) will reject a token whose `alg` header does not match. The `alg` list is not configurable.

```python
# core/security.py — enforced in ALL services
ALLOWED_ALGORITHMS = ["RS256"]  # Never ["RS256", "HS256"] or ["RS256", "none"]

def verify_token(token: str) -> dict:
    return jwt.decode(
        token,
        public_key,
        algorithms=ALLOWED_ALGORITHMS,
        audience="fairgig-api"   # audience claim required
    )
```

**Threat: Refresh Token Replay After Logout**

A worker logs out but their refresh token cookie is captured by malware. The attacker uses the token to obtain new access tokens.

**Mitigation:** Logout endpoint (`POST /api/auth/logout`) inserts the refresh token's `jti` into `token_blocklist`. Every subsequent refresh call checks this table. The blocklist entry expires at the token's original `exp` time. Purge job removes expired entries daily.

---

### 4.2 Screenshot Upload & File Serving

**Threat: Malicious File Upload (Web Shell, Polyglot)**

A worker uploads a file named `shell.php.jpg` or a JPEG with embedded PHP. If the server executes rather than serves it, remote code execution occurs.

**Mitigation — Server-Side MIME Validation:**
```python
import magic  # python-magic, reads file magic bytes

ALLOWED_MIME_TYPES = {"image/jpeg", "image/png", "image/webp"}
MAX_FILE_SIZE_BYTES = 5 * 1024 * 1024  # 5 MB

async def upload_screenshot(file: UploadFile, ...):
    contents = await file.read(5 * 1024 * 1024 + 1)  # Read max + 1 byte
    if len(contents) > MAX_FILE_SIZE_BYTES:
        raise HTTPException(413, "File too large")
    
    actual_mime = magic.from_buffer(contents[:2048], mime=True)
    if actual_mime not in ALLOWED_MIME_TYPES:
        raise HTTPException(415, "Unsupported media type")
    
    # Extension from MIME type — NEVER from original filename
    ext = {"image/jpeg": "jpg", "image/png": "png", "image/webp": "webp"}[actual_mime]
    stored_filename = f"{uuid4()}.{ext}"
    stored_path = UPLOAD_DIR / str(worker_id) / stored_filename
```

**Mitigation — NGINX prevents direct access to upload directory:**
```nginx
# NGINX config — internal location block
location /uploads/ {
    internal;  # Only accessible from NGINX X-Accel-Redirect, not from external requests
    alias /app/uploads/;
}
```

**Threat: Insecure Direct Object Reference (IDOR) on Screenshot Access**

A worker guesses another worker's screenshot URL path and downloads their screenshot.

**Mitigation:** `GET /api/earnings/screenshot/{record_id}` performs:
1. JWT validation → extract `user_id`
2. Database lookup: `SELECT worker_id FROM earnings_records WHERE id = :record_id`
3. If `record.worker_id != user_id` AND `user.role != "verifier"` → `HTTP 403`
4. If ownership confirmed → stream file using NGINX `X-Accel-Redirect` header (file never passes through Python process memory for large files)

---

### 4.3 CSV Bulk Import

**Threat: CSV Injection (Formula Injection)**

An attacker uploads a CSV where a cell value is `=CMD|' /C calc'!A0`. When opened in Excel, this executes the command.

**Mitigation:**
```python
FORMULA_PREFIXES = ('=', '+', '-', '@', '\t', '\r')

def sanitize_cell(value: str) -> str:
    """Strip formula injection prefixes from string cells."""
    while value and value[0] in FORMULA_PREFIXES:
        value = value[1:]
    return value.strip()
```

Additionally, numeric columns (`gross_earned`, `deductions`, `net_received`, `hours_worked`) are validated as `Decimal` with `ge=0`. Any string value in a numeric column causes the entire row to be rejected (not silently skipped). The rejection reason is logged per-row and returned in the import summary response.

**Threat: Resource Exhaustion via Large CSV**

A worker uploads a 100 MB CSV with 500,000 rows.

**Mitigation:** Two independent limits enforced in order:
1. NGINX: `client_max_body_size 2m;` — rejects the HTTP body before it reaches the Python service.
2. Pydantic validator on the CSV endpoint: row count checked after parsing header; if `row_count > 500`, returns `HTTP 422` immediately.

**Threat: CSV Encoding Attack**

A UTF-16 encoded file is uploaded. The parser reads garbage characters, some of which happen to form valid SQL fragments.

**Mitigation:** The CSV parser explicitly decodes with `encoding="utf-8"` and `errors="strict"`. Any non-UTF-8 byte raises a `UnicodeDecodeError` which is caught and returned as `HTTP 422 — Invalid encoding. CSV must be UTF-8.`

---

### 4.4 Anomaly Detection Endpoint (Unauthenticated)

**Surface:** `POST /api/anomaly/detect` — competition requirement mandates no authentication. This is the highest-risk surface in the system.

**Threat: Denial of Service via Compute Exhaustion**

Z-score computation on 500 records × 1,000 concurrent requests saturates CPU.

**Mitigations applied in combination:**

| Control | Specification |
|---|---|
| NGINX rate limit (per IP) | `limit_req_zone $binary_remote_addr zone=anomaly:10m rate=5r/m; burst=3 nodelay;` — 5 requests/minute/IP |
| Payload record count cap | Pydantic: `records: List[EarningsRecord] = Field(..., max_items=500)` — rejects at deserialization |
| Request body size cap | NGINX: `client_max_body_size 1m;` for the anomaly location block specifically |
| Uvicorn worker count | Anomaly service runs with `--workers 2` — limits concurrent compute, forcing queue via NGINX |
| Response timeout | NGINX `proxy_read_timeout 10s;` for anomaly upstream — kills hung computation |

**Threat: Data Exfiltration via Inference**

An attacker sends real worker data payloads to `/detect` to determine if a specific worker is anomalous (using the service as an oracle).

**Mitigation:** The endpoint is stateless — it computes anomalies on the provided payload only. It has no access to the database. It cannot confirm whether a provided `worker_id` exists. The response contains anomaly flags on the input data only — no cross-referencing with stored data.

**Threat: Payload Injection for SSRF or Memory Exhaustion**

A deeply nested JSON payload or a string field of 10 MB is sent.

**Mitigation:** All Pydantic fields have explicit `max_length` constraints:
```python
class EarningsRecord(BaseModel):
    worker_id: str = Field(..., max_length=36)     # UUID
    platform: str = Field(..., max_length=100)
    shift_date: date
    gross_earned: Decimal = Field(..., ge=0, max_digits=12, decimal_places=2)
    deductions: Decimal = Field(..., ge=0, max_digits=12, decimal_places=2)
    net_received: Decimal = Field(..., ge=0, max_digits=12, decimal_places=2)
    hours_worked: Decimal = Field(..., gt=0, max_digits=5, decimal_places=2)
```

---

### 4.5 Grievance Public Board

**Threat: XSS via Grievance Description**

A worker submits HTML/JavaScript in the `description` field. An advocate viewing the board executes the script.

**Mitigations (defence in depth — both layers required):**

Backend (Grievance Service, Node.js):
```typescript
import DOMPurify from 'isomorphic-dompurify';

// In complaints.controller.ts — before database write
const sanitizedDescription = DOMPurify.sanitize(description, { ALLOWED_TAGS: [] });
// ALLOWED_TAGS: [] strips ALL HTML — plain text only
```

Frontend (React):
```tsx
// grievance-board.tsx — NEVER use dangerouslySetInnerHTML for user content
<p className="text-sm text-muted">{complaint.description}</p>
// React's default JSX rendering auto-escapes — do NOT use dangerouslySetInnerHTML
```

**Threat: Worker Identity Exposure via Complaint Metadata**

A complaint is technically anonymous but contains unique phrasing, timestamps, and platform combinations that allow advocate-level users to identify individual workers.

**Mitigation:** The `GET /api/grievance/complaints` response schema explicitly omits `worker_id`. The response DTO contains: `{id, platform, category, description, status, tags, cluster_id, created_at}`. The `worker_id` field is stripped at the serialisation layer — not by hoping the frontend omits it.

```typescript
// complaint.schema.ts — response type
const ComplaintPublicResponse = ComplaintSchema.omit({ workerId: true });
```

**Threat: Spam and Coordinated Complaint Bombing**

A single worker submits 500 identical complaints to overwhelm the moderation queue.

**Mitigation:** Rate limit on `POST /api/grievance/complaints`: 10 complaints per worker per 24-hour window enforced at the application layer (count query before insert). Additionally, duplicate detection: complaints with identical `(platform, category, description)` from the same worker within 24 hours are rejected with `HTTP 409 Conflict`.

---

### 4.6 Analytics & Privacy (k-Anonymity)

**Threat: k-Anonymity Re-identification via Repeated Queries**

An advocate makes a series of queries to `GET /api/analytics/advocate/zone-distribution` with progressively narrower `from`/`to` date ranges and specific zones, correlating changes in the aggregate to identify an individual worker's income.

**Mitigations:**

1. **k-anonymity threshold in SQL (not post-processing):**
```sql
SELECT
    u.city_zone,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY e.net_received) AS median_net,
    COUNT(DISTINCT e.worker_id) AS worker_count
FROM earnings_records e
JOIN users u ON e.worker_id = u.id
WHERE e.shift_date BETWEEN :date_from AND :date_to
GROUP BY u.city_zone
HAVING COUNT(DISTINCT e.worker_id) >= 5  -- k-anonymity: suppress zones with < 5 workers
```

2. **Date range minimum:** The `from`/`to` date range is validated to span at least 7 days. Queries for a single day (which would narrow the population) are rejected with `HTTP 422`.

3. **No individual record access for advocates:** The Analytics Service has zero endpoints that return individual worker records. This is enforced at the DB role level (`analytics_reader` can only `SELECT` from aggregate views, not from `users` or `earnings_records` directly).

**Threat: Vulnerability Flag List Exposes Individual Workers**

`GET /api/analytics/advocate/vulnerability-flags` returns workers with >20% MoM income drop. If the response includes worker IDs or counts of 1, individual workers are identified.

**Mitigation:** The endpoint returns counts only:
```json
{
  "total": 14,
  "by_platform": {"Careem": 6, "Uber": 5, "Bykea": 3},
  "by_zone": {"Gulberg": 4, "DHA Lahore": 3, "Johar Town": 7}
}
```
Any zone or platform bucket with count < 5 is suppressed and rolled into an `"other"` category.

---

### 4.7 Income Certificate Renderer

**Threat: Certificate Content Injection via Jinja2**

Worker's `full_name` contains `{{ config.SECRET_KEY }}`. Jinja2 evaluates this if the sandbox is not properly configured.

**Mitigation:** Jinja2 `Environment` is configured with `autoescape=True` and `undefined=StrictUndefined`. All variables are rendered through `{{ value }}` — they are HTML-entity-escaped at render time. The template does NOT use `| safe` on any user-provided field. Additionally, the template uses a whitelist of exactly the variables it expects; any extra variable in the context raises `StrictUndefined` error.

**Threat: Certificate Reference Number Forgery**

An attacker generates a plausible `FG-2026-XXXXXX-XXXX` reference and presents a fraudulent certificate.

**Mitigation:** The reference is HMAC-SHA256 signed:
```python
import hmac, hashlib

def generate_reference(worker_id: str, date_from: date, date_to: date, secret: str) -> str:
    year = date_from.year
    msg = f"{worker_id}:{date_from.isoformat()}:{date_to.isoformat()}:{year}"
    h = hmac.new(secret.encode(), msg.encode(), hashlib.sha256).hexdigest()
    worker_part = hashlib.sha256(worker_id.encode()).hexdigest()[:6].upper()
    range_part = h[:4].upper()
    return f"FG-{year}-{worker_part}-{range_part}"
```
A verifier can submit the reference + worker ID + date range to a future verification endpoint to confirm authenticity. Guessing the 4-character HMAC fragment is a 1-in-1,048,576 chance.

---

### 4.8 Inter-Service Internal Endpoints

**Threat: Unauthorized Access to Internal Endpoints**

The Analytics Service calls `GET /internal/complaints/category-counts` on the Grievance Service. If this endpoint is publicly accessible, any caller can query complaint aggregates without authentication.

**Mitigation — INTERNAL_SECRET header:**
```typescript
// Grievance Service — internal route middleware
const requireInternalSecret = (req: Request, res: Response, next: NextFunction) => {
    const secret = req.headers['x-internal-secret'];
    if (!secret || secret !== process.env.INTERNAL_SECRET) {
        return res.status(401).json({ error: "Unauthorized" });
    }
    next();
};

// Applied to all /internal/* routes
router.get('/internal/complaints/category-counts', requireInternalSecret, handler);
```

**Mitigation — NGINX does not proxy `/internal/` prefix:**
```nginx
# nginx.conf — explicit: only /api/ prefix is proxied
location /api/grievance/ {
    proxy_pass http://localhost:8004/api/grievance/;
}
# No location block for /internal/ — requests to /internal/ hit NGINX default 404
```

**Mitigation — `INTERNAL_SECRET` rotation:** The secret is a 64-character cryptographically random hex string generated at service startup time and stored only in environment variables. It is never logged.

---

## 5. Trust Boundary Map

```
════════════════════════════════════════════════════════════════════════════
ZONE 0 — PUBLIC INTERNET (Zero Trust)
────────────────────────────────────────────────────────────────────────────
  Anonymous user browsers
  Competition judges (for anomaly endpoint)
  Any IP address

  ↓ HTTPS / Rate-limited by NGINX
════════════════════════════════════════════════════════════════════════════
ZONE 1 — NGINX REVERSE PROXY (TLS Termination, Header Injection, Rate Limiting)
────────────────────────────────────────────────────────────────────────────
  Trust: TLS certificate validity only
  Controls: rate limits, body size limits, security headers, /internal/ blocking

  ↓ HTTP (localhost only)
════════════════════════════════════════════════════════════════════════════
ZONE 2 — AUTHENTICATED API SURFACE (Requires Valid RS256 JWT)
────────────────────────────────────────────────────────────────────────────
  Auth Service    :8001  → Issues / validates tokens
  Earnings Service :8002  → Trusts JWT from ZONE 0 (verified via JWKS)
  Grievance Service :8004 → Trusts JWT from ZONE 0 (verified via JWKS)
  Analytics Service :8005 → Trusts JWT from ZONE 0 (verified via JWKS)
  Certificate Service :8006 → Trusts JWT from ZONE 0 (verified via JWKS)

  Trust boundary: RS256 JWT with audience="fairgig-api" and valid exp claim.
  A forged or expired token is rejected by every service independently.

════════════════════════════════════════════════════════════════════════════
ZONE 2a — UNAUTHENTICATED API SURFACE (Anomaly Only, Rate Limited)
────────────────────────────────────────────────────────────────────────────
  Anomaly Service :8003 POST /detect
  Trust: NGINX rate limit only (5r/min/IP)
  No database access. Stateless computation.

════════════════════════════════════════════════════════════════════════════
ZONE 3 — INTER-SERVICE INTERNAL NETWORK (INTERNAL_SECRET)
────────────────────────────────────────────────────────────────────────────
  Analytics Service → Grievance Service (/internal/complaints/category-counts)
  Earnings Service  → Anomaly Service   (POST /detect, fire-and-forget)
  Certificate Service → Earnings Service (GET /earnings/worker/{id}/verified)

  Trust: INTERNAL_SECRET header (64-char random hex)
  All calls are localhost-to-localhost only.
  None of these paths are exposed through NGINX.

════════════════════════════════════════════════════════════════════════════
ZONE 4 — DATABASE LAYER (Least-Privilege Roles)
────────────────────────────────────────────────────────────────────────────
  fairgig_main    :5432  → fairgig_app (DML) + analytics_reader (SELECT only)
  fairgig_grievance :5433 → grievance_app (DML, Prisma-managed)

  No service has SUPERUSER or DDL privileges at runtime.
  Migrations run separately with a migration-only role (CI/CD only).
════════════════════════════════════════════════════════════════════════════
```

---

## 6. Residual Risk Register

After all mitigations, the following risks remain accepted for v1.0, documented with rationale.

| Risk ID | Threat | Residual Risk Level | Rationale for Acceptance | Planned Resolution |
|---|---|---|---|---|
| RR-01 | Unauthenticated anomaly endpoint DoS | **MEDIUM** | Mandatory competition requirement; NGINX rate limiting reduces but does not eliminate risk | v2: Add an API key mechanism for the judge endpoint |
| RR-02 | No 2FA on worker accounts | **MEDIUM** | Explicitly out of scope per PRD v1.0 §7; JWT + bcrypt-12 + HttpOnly cookies is the approved posture | v2: OTP-based 2FA |
| RR-03 | Local HTTP in dev (no TLS) | **LOW** | Dev-only risk; production enforces HTTPS; documented constraint | v2: Local HTTPS via mkcert |
| RR-04 | No centralised log aggregation / SIEM | **LOW** | Competition scope; stdout logging provides forensic capability for demo | v2: ELK stack or similar |
| RR-05 | Screenshot files on local disk (not object storage) | **LOW** | Explicit v1 design decision (PRD §8.2); NGINX `internal` directive prevents direct access | v2: S3-compatible object storage |
| RR-06 | No automated GDPR right-to-erasure tooling | **LOW** | Out of scope per PRD §7; manual admin deletion is the documented v1 procedure | v2: Automated deletion API |
| RR-07 | Certificate forgery (4-char HMAC fragment) | **LOW** | 1-in-1,048,576 chance per attempt; rate limiting on certificate endpoint reduces brute force feasibility | v2: Full HMAC in reference + public verification endpoint |
| RR-08 | Cross-DB referential integrity (grievance workerId) | **LOW** | Application-layer enforcement is sufficient for v1; soft-delete sentinel pattern handles deletion | v2: Event-driven sync |

---

## 7. Performance Budgets

Performance budgets are **hard limits**. Exceeding a budget is a blocking issue. Budgets are measured under the conditions specified (seeded database with 120 workers, ~3,600 earnings records, 60 complaints, as defined in TAD v1.0 §15).

### 7.1 API Response Time Budgets (Per Service)

All measurements are at the 95th percentile (p95) under a simulated load of 10 concurrent users, on the seeded dataset, on commodity development hardware (Intel i5 / 16 GB RAM equivalent). No caching layer is applied.

#### Auth Service `:8001`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `POST /api/auth/register` | POST | ≤ 300 ms | ≤ 600 ms | bcrypt-12 hashing dominates; ~250 ms is unavoidable by design |
| `POST /api/auth/login` | POST | ≤ 300 ms | ≤ 600 ms | Same as register; bcrypt verification |
| `POST /api/auth/refresh` | POST | ≤ 50 ms | ≤ 100 ms | JTI blocklist lookup + JWT sign; must be fast for silent refresh |
| `POST /api/auth/logout` | POST | ≤ 50 ms | ≤ 100 ms | Single DB write |
| `GET /.well-known/jwks.json` | GET | ≤ 10 ms | ≤ 30 ms | Static key material; should be cached at NGINX level |

#### Earnings Service `:8002`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `POST /api/earnings/` | POST | ≤ 100 ms | ≤ 200 ms | Single row insert + async anomaly dispatch (fire-and-forget; does not block response) |
| `GET /api/earnings/` | GET | ≤ 100 ms | ≤ 200 ms | Paginated; max 50 rows per page; indexed on `worker_id` |
| `GET /api/earnings/{id}` | GET | ≤ 50 ms | ≤ 100 ms | Single row lookup by PK |
| `POST /api/earnings/upload-screenshot` | POST | ≤ 500 ms | ≤ 1,000 ms | Disk I/O for 5 MB file; MIME validation included |
| `GET /api/earnings/screenshot/{id}` | GET | ≤ 200 ms | ≤ 500 ms | Streamed from disk; budget includes ownership DB check |
| `POST /api/earnings/import-csv` | POST | ≤ 2,000 ms | ≤ 4,000 ms | 500 rows × validation per row; bulk insert; acceptable for a batch operation |
| `GET /api/earnings/verification-queue` | GET | ≤ 150 ms | ≤ 300 ms | Filtered by `status=pending`; indexed on `verification_status` |
| `PATCH /api/earnings/{id}/verify` | PATCH | ≤ 100 ms | ≤ 200 ms | Status update + timestamp |

#### Anomaly Service `:8003`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `POST /api/anomaly/detect` | POST | ≤ 200 ms | ≤ 500 ms | Z-score + MoM on ≤ 500 records; NumPy vectorised; no DB |
| `GET /api/anomaly/flags/{worker_id}` | GET | ≤ 100 ms | ≤ 200 ms | Filtered DB query; indexed on `worker_id` |
| `PATCH /api/anomaly/flags/{id}/dismiss` | PATCH | ≤ 50 ms | ≤ 100 ms | Single row update |

#### Grievance Service `:8004`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `POST /api/grievance/complaints` | POST | ≤ 100 ms | ≤ 200 ms | Single Prisma insert + DOMPurify sanitisation + tag extraction |
| `GET /api/grievance/complaints` | GET | ≤ 100 ms | ≤ 200 ms | Paginated list; indexed on `status`, `platform` |
| `GET /api/grievance/complaints/{id}` | GET | ≤ 50 ms | ≤ 100 ms | Single row PK lookup |
| `PATCH /api/grievance/complaints/{id}/status` | PATCH | ≤ 100 ms | ≤ 200 ms | State machine transition + validation |
| `POST /api/grievance/clusters` | POST | ≤ 150 ms | ≤ 300 ms | Cluster create + associate complaint IDs |
| `GET /api/grievance/clusters` | GET | ≤ 100 ms | ≤ 200 ms | List with complaint count aggregation |

#### Analytics Service `:8005`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `GET /api/analytics/worker/dashboard` | GET | ≤ 200 ms | ≤ 400 ms | Aggregate over worker's own records; no cross-worker data |
| `GET /api/analytics/worker/city-median` | GET | ≤ 300 ms | ≤ 600 ms | `PERCENTILE_CONT` window function + k-anonymity filter; heavier query |
| `GET /api/analytics/advocate/commission-trend` | GET | ≤ 400 ms | ≤ 800 ms | 12-month GROUP BY platform; indexed on `platform`, `shift_date` |
| `GET /api/analytics/advocate/zone-distribution` | GET | ≤ 400 ms | ≤ 800 ms | Cross-join of earnings + users; k-anonymity HAVING clause |
| `GET /api/analytics/advocate/complaint-categories` | GET | ≤ 300 ms | ≤ 600 ms | HTTP call to Grievance Service `/internal/` included in budget |
| `GET /api/analytics/advocate/vulnerability-flags` | GET | ≤ 500 ms | ≤ 1,000 ms | MoM delta calculation across all workers; most expensive query |
| `GET /api/analytics/advocate/export` | GET | ≤ 2,000 ms | ≤ 4,000 ms | CSV generation; acceptable for a batch download |

#### Certificate Service `:8006`

| Endpoint | Method | p50 Budget | p95 Budget | Notes |
|---|---|---|---|---|
| `POST /api/certificate/generate` | POST | ≤ 400 ms | ≤ 800 ms | HTTP call to Earnings Service + Jinja2 render + HMAC generation |
| `GET /api/certificate/preview/{reference}` | GET | ≤ 300 ms | ≤ 600 ms | Re-fetch verified records + re-render template |

---

### 7.2 Frontend Performance Budgets (Lighthouse & Web Vitals)

Measured with Lighthouse CLI in simulated mobile throttling (Moto G Power profile: 4x CPU throttle, Fast 4G), on the seeded application with a logged-in worker session. Measurements taken on the **Worker Dashboard** page (most data-dense page in the application).

#### Lighthouse Score Targets (Worker Dashboard)

| Category | Minimum Score | Target Score | Notes |
|---|---|---|---|
| Performance | **≥ 85** | ≥ 90 | Primary constraint: mobile-first users on mid-range Android |
| Accessibility | **≥ 90** | ≥ 95 | WCAG 2.1 AA for key interactive elements |
| Best Practices | **≥ 90** | ≥ 95 | HTTPS, no mixed content, no deprecated APIs |
| SEO | **≥ 80** | ≥ 85 | Meta tags, robots.txt, meaningful page titles |

#### Core Web Vitals (Worker Dashboard — Mobile Simulated)

| Metric | Hard Limit | Target | Measurement Condition |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | ≤ 2,500 ms | ≤ 1,800 ms | Dashboard summary card with 4 KPI widgets |
| **FID** (First Input Delay) | ≤ 100 ms | ≤ 50 ms | First click on "Log a Shift" button |
| **CLS** (Cumulative Layout Shift) | ≤ 0.10 | ≤ 0.05 | No skeleton → content shift; use fixed-height placeholder cards |
| **INP** (Interaction to Next Paint) | ≤ 200 ms | ≤ 150 ms | Form field interactions |
| **TTFB** (Time to First Byte) | ≤ 800 ms | ≤ 500 ms | Initial HTML from NGINX |
| **FCP** (First Contentful Paint) | ≤ 1,800 ms | ≤ 1,200 ms | Navigation bar + page shell |

#### Page-Specific Load Time Budgets

| Page | Budget (Time to Interactive) | Key Constraint |
|---|---|---|
| Login / Register | ≤ 1,500 ms | No data fetching; pure form render |
| Worker Dashboard | ≤ 3,000 ms | 4 API calls in parallel via React Query; chart render |
| Grievance Board | ≤ 2,500 ms | Paginated list; first page ≤ 20 items |
| Advocate Analytics Panel | ≤ 4,000 ms | 4 KPI widgets with chart data; heaviest page |
| Income Certificate (print view) | ≤ 2,000 ms | Single API call; no charts; print CSS |
| Verification Queue | ≤ 2,500 ms | Paginated list with thumbnail previews |

---

### 7.3 Bundle Size Budgets

Measured as gzip-compressed sizes from `vite build` output. These budgets are enforced via Vite's built-in `build.chunkSizeWarningLimit` and a post-build CI check.

| Asset Type | Hard Limit (gzip) | Notes |
|---|---|---|
| **Initial JS bundle** (entry chunk) | ≤ 150 KB | Auth pages + shell only; all feature code is lazy-loaded |
| **Total JS** (all chunks, lazy included) | ≤ 500 KB | Entire application JS budget |
| **Vendor chunk** (React + React Router + Zustand) | ≤ 80 KB | Stable libraries; long cache TTL |
| **Recharts chunk** (charts library) | ≤ 80 KB | Lazy-loaded; only loaded on Dashboard and Analytics pages |
| **CSS bundle** (Tailwind purged) | ≤ 20 KB | Tailwind purge eliminates unused utility classes |
| **Per lazy-loaded route chunk** | ≤ 50 KB | Individual page bundles |
| **Total transfer on first load** | ≤ 300 KB | Initial JS + CSS + HTML; no deferred chunks counted |

**Enforcement:**
```javascript
// vite.config.ts
export default defineConfig({
  build: {
    chunkSizeWarningLimit: 150,  // warns at 150 KB uncompressed (~50 KB gzip)
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom', 'react-router-dom', 'zustand'],
          charts: ['recharts'],
          forms: ['react-hook-form', 'zod'],
        }
      }
    }
  }
})
```

**CI gate (post-build script):**
```bash
# scripts/check-bundle-size.sh
INITIAL_BUNDLE=$(gzip -c dist/assets/index-*.js | wc -c)
if [ $INITIAL_BUNDLE -gt 153600 ]; then  # 150 KB in bytes
  echo "FAIL: Initial bundle exceeds 150 KB gzip (actual: ${INITIAL_BUNDLE} bytes)"
  exit 1
fi
```

---

### 7.4 Database Query Budgets

Measured with `EXPLAIN (ANALYZE, BUFFERS)` on the seeded dataset (120 workers, ~3,600 earnings records, 60 complaints). No query result caching is applied in v1.

| Query | Hard Limit (execution time) | Required Index | Notes |
|---|---|---|---|
| Worker earnings list (paginated, 50 rows) | ≤ 20 ms | `idx_earnings_worker_id` | Most frequent query; must be a fast index scan |
| Verification queue (pending records) | ≤ 30 ms | `idx_earnings_vstatus` | Must not full-scan the table |
| MoM income drop (analytics aggregate) | ≤ 200 ms | `idx_earnings_shift_date` | Window function over all records for a worker |
| City-zone median (`PERCENTILE_CONT`) | ≤ 500 ms | `idx_earnings_platform`, `idx_users_zone` | Cross-join; most expensive analytics query at seed scale |
| Commission trend (12-month GROUP BY) | ≤ 300 ms | `idx_earnings_platform` | GROUP BY platform + month |
| Vulnerability flags count (all workers) | ≤ 500 ms | `idx_earnings_shift_date` | Full-scan is acceptable here; infrequent query |
| JTI blocklist lookup (on every refresh) | ≤ 5 ms | `idx_token_blocklist_jti` | Extremely hot path; must be covered index scan |
| Anomaly flags for worker (dashboard) | ≤ 20 ms | `idx_anomaly_worker_id` | Indexed FK lookup |

**Enforcement:** A query profiling script (`scripts/profile_queries.py`) runs against the seeded database in CI and fails if any query exceeds its budget.

---

### 7.5 File & Upload Budgets

| Operation | Hard Limit | Enforcement Point |
|---|---|---|
| Screenshot upload (max file size) | 5 MB | NGINX `client_max_body_size` + application-layer size check before disk write |
| Screenshot MIME validation time | ≤ 50 ms | In-process `python-magic` check on first 2 KB of file |
| Screenshot disk write | ≤ 200 ms | Async file write using `aiofiles`; does not block event loop |
| CSV upload (max file size) | 2 MB | NGINX `client_max_body_size` for `/api/earnings/import-csv` specifically |
| CSV parse + validate (500 rows) | ≤ 1,000 ms | In-memory pandas parse; no streaming needed at this scale |
| CSV bulk insert (500 rows) | ≤ 1,500 ms | SQLAlchemy `bulk_save_objects` or `execute_many` pattern |
| Certificate HTML render (Jinja2) | ≤ 100 ms | Template is precompiled at startup; render is string substitution only |

---

### 7.6 Anomaly Detection Throughput Budget

The anomaly service must meet these budgets when called both by the Earnings Service (internal, per-shift) and by judges directly (external, potentially with large payloads).

| Scenario | Payload Size | Budget | Notes |
|---|---|---|---|
| Per-shift internal check (Earnings → Anomaly) | 1 record + 9 historical | ≤ 50 ms | Fire-and-forget; does not block the earnings save response |
| Judge test payload (full history) | 30 records | ≤ 150 ms | Typical seeded test worker history |
| Maximum payload | 500 records | ≤ 500 ms | Enforced by Pydantic `max_items=500` |
| Concurrent load (NGINX burst=3) | 3 parallel requests of 500 records each | ≤ 1,500 ms total | Tests NumPy vectorisation under load |

**NumPy vectorisation requirement:** The Z-score deduction spike detector must use `numpy.zscore` or equivalent vectorised operation. A Python loop over records is prohibited — on 500 records, a loop would approach the 500 ms budget from loop overhead alone.

```python
# core/deduction_spike.py — required implementation pattern
import numpy as np
from scipy.stats import zscore

def detect_deduction_spike(records: list[EarningsRecord]) -> list[AnomalyFlag]:
    rates = np.array([float(r.deduction_rate) for r in records])
    z_scores = zscore(rates)  # Vectorised — O(n), not O(n²)
    spikes = np.where(np.abs(z_scores) >= Z_SCORE_THRESHOLD)[0]
    return [build_flag(records[i], z_scores[i]) for i in spikes]
```

---

### 7.7 Budget Enforcement Strategy

Budgets are enforced at three points in the development lifecycle:

**Design-time (architecture):**
- Bundle chunk assignments defined in `vite.config.ts` before any feature code is written.
- Database indexes defined in the initial Alembic migration — not added reactively.
- Anomaly service algorithm specified as NumPy vectorised (prohibiting loop-based implementation).

**Development-time (local tooling):**
- `vite build` emits chunk size warnings at 150 KB.
- `EXPLAIN ANALYZE` run against every new query during development (documented in the engineering runbook).
- Lighthouse CLI available locally via `npm run lighthouse`.

**CI gate (automated, blocking):**

| CI Check | Tool | Failure Condition |
|---|---|---|
| Bundle size | `scripts/check-bundle-size.sh` post-build | Initial chunk > 150 KB gzip |
| API response times | `locust` or `httpx` load test script (10 concurrent users, 60-second run) | Any endpoint p95 > budget |
| Database query times | `scripts/profile_queries.py` against seeded DB | Any query > budget |
| Lighthouse scores | Lighthouse CI (`lhci autorun`) | Performance < 85 or Accessibility < 90 |
| Security headers | `scripts/check-headers.sh` (curl + grep) | Any required header absent |
| Dependency audit | `pip-audit` + `npm audit` | Any HIGH/CRITICAL CVE |

---

## 8. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 2026 | FairGig Engineering Team | Initial release. Full threat model covering OWASP Top 10 applied to FairGig's exact architecture, feature-specific attack vector analysis for all 8 high-risk surfaces, trust boundary map, residual risk register, and complete performance budgets covering API response times, Core Web Vitals, Lighthouse targets, bundle sizes, database query limits, file upload limits, and anomaly throughput budgets. |

---

*— End of Document —*

*FairGig Security Threat Model & Performance Budgets v1.0 | SOFTEC 2026 | FairGig Engineering*
