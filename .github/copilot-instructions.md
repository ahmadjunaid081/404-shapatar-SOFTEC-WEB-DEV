# FairGig — AI Agent System Instructions
# .github/copilot-instructions.md

## 1. Project Context
FairGig is a polyglot microservices web platform that gives Pakistani gig workers
(Careem/Uber/Bykea riders) verifiable income records, algorithmic anomaly detection
on platform deductions, and collective grievance tooling — across three roles:
Worker, Verifier, and Advocate.

## 2. Tech Stack
**Frontend:** React 18 + TypeScript 5 · Vite 5 · React Router 6 · TanStack Query 5
· Zustand 4 · Axios 1 · React Hook Form 7 + Zod 3 · Tailwind CSS 3 · shadcn/ui
· Recharts 2 · Lucide React

**Backend (Python 3.12 / FastAPI):** Auth :8001 · Earnings :8002 · Anomaly :8003
· Analytics :8005 · Certificate :8006 — SQLAlchemy 2 async · Alembic · Pydantic v2

**Backend (Node 20 / Express 4):** Grievance :8004 — Prisma 5 · Zod

**DB:** PostgreSQL 16 · `fairgig_main` :5432 · `fairgig_grievance` :5433

**Auth:** RS256 JWT · bcrypt cost=12 · access token in memory · refresh in
HttpOnly+Secure+SameSite=Strict cookie

## 3. Agent Behavior & Workflow
- **READ FIRST.** Before writing any code, re-read `/docs/PRD_v1_0.md`,
  `/docs/TAD_v1_0.md`, and `/docs/Security_Threat_Model_v1_0.md` for the
  relevant section. Never infer architecture from code alone.
- **PLAN BEFORE CODE.** Output a bullet-point implementation plan and wait for
  explicit approval before writing application code.
- **TDD mandatory.** Write the failing test first; implement only enough code to
  make it pass; refactor. No test → no merge.
- **One service at a time.** Never edit files across more than one service boundary
  in a single task. Cross-service changes require a separate approved plan.
- **No scope creep.** Features listed in PRD §7 (Out of Scope) must never be
  implemented. If a task seems to require one, halt and ask.
- **Migration required.** Every schema change needs an Alembic migration (Python
  services) or `prisma migrate dev` (Grievance). Never mutate the DB by hand.
- **Verify budgets.** All new API endpoints must target p95 ≤ 200 ms. New JS
  chunks must keep initial bundle ≤ 150 KB gzip. Flag if uncertain.
  **Strict port adherence.** Strictly adhere to the port assignments: React (5173), 
  Auth (8001), Earnings (8002), Anomaly (8003), Grievance (8004), Analytics (8005), 
  Certificate (8006). Never change these.

## 4. Coding Standards
**TypeScript / Frontend**
- `strict: true` in `tsconfig.json`. No `any`, no `@ts-ignore`, no type assertions
  without a comment explaining why.
- All API response shapes defined as Zod schemas; infer TS types from schema.
- No inline `style={{}}`. All styling via Tailwind utility classes only.
- Every interactive element: `aria-label` or visible label, keyboard-navigable,
  role attribute where semantics are ambiguous. Use shadcn/ui primitives — never
  roll custom modal/dialog/tooltip from scratch.
- Error boundaries required on every route. All async operations handle loading,
  error, and empty states explicitly — no silent failures.
- Access token stored in Zustand memory only. `localStorage`/`sessionStorage` are
  forbidden for any auth or PII data.

**Python / FastAPI**
- Pydantic v2 models for every request and response. No `model: dict`. No `Any`.
  Financial fields: `Decimal` with `ge=0`. Dates: `date` with `le=date.today()`.
  All string fields: explicit `max_length`.
- All DB queries via SQLAlchemy ORM with bound parameters. `session.execute(text(…))`
  with string interpolation is a blocking violation.
- `async def` for all route handlers and DB calls. No synchronous blocking I/O in
  the event loop.
- Jinja2 templates: `autoescape=True` always. `| safe` filter is prohibited on any
  user-supplied variable.

**Node / Express (Grievance Service)**
- All routes typed with TypeScript. Prisma queries only — no raw SQL.
- Zod schema validation middleware on every route before the controller executes.
- `isomorphic-dompurify` with `ALLOWED_TAGS: []` on every user-supplied string
  before Prisma write.

**Universal**
- No `console.log` in production paths. Use structured JSON logger.
- Every function: explicit return type. No implicit returns.
- All environment variables loaded through a validated Settings/config class at
  startup. Never `os.environ.get("KEY")` inline in business logic.

## 5. Security Guardrails
- **Never log PII.** Email → SHA-256 hash before logging. No passwords, tokens,
  names, or phone numbers in any log line.
- **Parameterised queries only.** ORM or Prisma query builder exclusively.
  String-interpolated SQL = immediate revert.
- **Role enforcement.** Every FastAPI route uses `Depends(require_role([…]))` at
  the decorator level. Role check in the handler body is insufficient.
- **Ownership check before existence check.** Cross-worker record access → `HTTP
  403`, not `404`. Check ownership before confirming the record exists.
- **File uploads:** validate MIME via `python-magic` (file bytes, not extension).
  Store as `{uuid4()}.{ext}` — discard original filename entirely. Serve only via
  authenticated endpoint with ownership check; never as a static path.
- **CSV imports:** strip leading `= + - @ \t \r` from all string cells. Reject
  non-UTF-8 encoding. Skip rows where matching verified record already exists.
- **JWT:** `algorithms=["RS256"]` — single-element constant, never configurable.
  Verify `audience` claim. Check JTI blocklist on every refresh call.
- **k-anonymity:** Analytics SQL must include `HAVING COUNT(DISTINCT worker_id) >= 5`.
  Never enforce in post-processing; enforce in the query.
- **Internal endpoints:** require `X-Internal-Secret` header. NGINX must not proxy
  any `/internal/` prefix. Internal URLs are localhost-only constants — never
  accept a URL from user input.
- **CORS:** `allow_origins` loaded from env var; Pydantic rejects `"*"` as a value.
- **Anomaly endpoint:** rate-limited at NGINX (5r/min/IP). Pydantic
  `max_items=500` on records list. NumPy vectorised zscore — no Python loops over
  records.
- **Secrets:** `.env` is gitignored. CI fails on any committed `.env` file.
  `INTERNAL_SECRET` is 64-char random hex; never hardcoded, never logged.