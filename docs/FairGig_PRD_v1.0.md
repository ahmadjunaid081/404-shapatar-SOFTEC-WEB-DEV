# FairGig — Gig Worker Income & Rights Platform
## Product Requirements Document v1.0

| Field | Value |
|---|---|
| Version | 1.0 — Initial Release |
| Date | April 2026 |
| Competition | SOFTEC 2026 — Web Dev Track |
| Issued by | FairGig Engineering Team |
| Status | **APPROVED FOR DEVELOPMENT** |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Goals & Success Metrics](#2-goals--success-metrics)
3. [User Personas](#3-user-personas)
4. [Core User Flows](#4-core-user-flows)
5. [User Stories & Acceptance Criteria (BDD)](#5-user-stories--acceptance-criteria-bdd)
6. [Functional Requirements Matrix](#6-functional-requirements-matrix)
7. [Out of Scope (v1)](#7-out-of-scope-v1)
8. [Constraints & Assumptions](#8-constraints--assumptions)
9. [Data Model Overview](#9-data-model-overview-entity-summary)
10. [Privacy & Security Requirements](#10-privacy--security-requirements)
11. [Document Revision History](#11-document-revision-history)

---

## 1. Executive Summary

Pakistan is home to tens of millions of informal gig workers — ride-hailing drivers, food delivery riders, domestic workers, and freelancers — who operate without payslips, unified income records, or any institutional protection when platforms alter commission rates or deactivate accounts without explanation.

FairGig is a multi-service web platform that solves three compounding failures:

- **Financial invisibility:** workers cannot prove their income to landlords or banks.
- **Algorithmic opacity:** workers cannot audit whether platform deductions are accurate.
- **Collective isolation:** systemic patterns of unfairness are invisible to individual workers and advocates alike.

This PRD defines every product requirement, user flow, acceptance criterion, and explicit scope boundary for FairGig v1.0, the competition deliverable.

---

## 2. Goals & Success Metrics

| Business Goal | Measurable Metric | v1.0 Target |
|---|---|---|
| Empower gig worker financial identity | Workers who generate a verifiable income certificate | ≥ 1 complete certificate generated in demo |
| Surface platform unfairness | Anomaly flags raised on seeded data set | Anomaly service returns ≥ 2 flags on test payload |
| Enable collective grievance | Complaints posted and clustered on grievance board | ≥ 3 complaints tagged and clustered in demo data |
| Provide advocate-grade analytics | Advocate panel loads with live aggregated KPIs | All 4 KPI widgets render with seeded data |
| Multi-role, secure access | JWT role enforcement across all services | Accessing worker endpoint with advocate token → 403 |

---

## 3. User Personas

### 3.1 Gig Worker (Primary User)

| Attribute | Detail |
|---|---|
| Name | Rizwan, 28, Lahore |
| Role | Uber Eats delivery rider + occasional Careem driver |
| Tech literacy | Owns a mid-range Android smartphone; comfortable with WhatsApp and mobile banking apps |
| Pain points | Cannot prove income for a rental agreement; suspects Careem changed commission structure in January but has no proof; does not know other riders are experiencing the same issue |
| Goals | Generate a printable income record; understand how much he actually earns per hour after deductions; report the commission change |
| Key constraint | Must not be required to enter complex financial data; language must be Urdu-friendly (v2 — see OOS) |

### 3.2 Verifier

| Attribute | Detail |
|---|---|
| Name | Sara, 34, FAST-NU graduate, labour NGO employee |
| Role | Reviews uploaded screenshots of earnings, approves or disputes records |
| Tech literacy | Proficient with web applications; comfortable interpreting earnings screenshots |
| Responsibilities | Process screenshot verification queue within 24 hours; leave clear discrepancy notes when flagging |
| Pain points | No structured queue; currently uses WhatsApp and spreadsheets; cannot escalate systemic patterns to analysts |

### 3.3 Labour Advocate / Analyst

| Attribute | Detail |
|---|---|
| Name | Imran, 45, policy director at a labour rights organisation |
| Role | Monitors macro trends; identifies workers at risk; escalates complaint clusters to platform companies |
| Tech literacy | High; comfortable with dashboards, charts, CSV exports |
| Needs | Real aggregated data, not anecdotes; privacy-safe individual lookups; a vulnerability flag list he can act on |
| Key constraint | Must not be able to identify individual workers from aggregate views |

### 3.4 Worker Community (Anonymous Board User)

Any registered or anonymous user who posts rate intelligence or complaints to the community bulletin board. Moderation is performed by Advocates.

---

## 4. Core User Flows

Each flow below describes the primary path (happy path). Error paths and edge cases are captured in the Acceptance Criteria in Section 5.

### 4.1 Flow: Gig Worker Onboards & Logs First Shift

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Worker | Visits FairGig URL, clicks 'Register' | Auth Service renders registration form |
| 2 | Worker | Enters name, phone/email, password, selects role = Worker, selects primary platform (e.g. Careem) | Auth Service validates uniqueness, hashes password (bcrypt, cost 12), issues JWT pair (access 15 min, refresh 7 day), sets HttpOnly cookie |
| 3 | Worker | Lands on Worker Dashboard (empty state) | Frontend fetches earnings summary — returns zeros; dashboard renders onboarding prompt |
| 4 | Worker | Clicks 'Log a Shift', fills form: Platform, Date, Hours Worked, Gross Earned, Deductions, Net Received | Earnings Service validates all fields (non-negative numbers, date not in future), saves record with status = unverified |
| 5 | Worker | Optionally uploads an earnings screenshot for verification | Earnings Service stores file reference, sets verification_status = pending |
| 6 | Worker | Views updated dashboard showing the new shift entry | Worker sees analytics re-calculated with new data point; verification badge shows 'Pending' |

### 4.2 Flow: Verifier Reviews a Screenshot

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Verifier | Logs in, navigates to Verification Queue | Earnings Service returns all records with verification_status = pending, ordered oldest-first |
| 2 | Verifier | Opens a pending record | System displays side-by-side: worker-entered figures vs uploaded screenshot thumbnail |
| 3a (Approve) | Verifier | Clicks 'Confirm' after screenshot matches figures | Record status updated to verified; worker notified via in-app badge |
| 3b (Flag) | Verifier | Clicks 'Flag Discrepancy', enters mandatory note (e.g. 'Net received on screenshot = 3,400 but worker entered 4,000') | Record status = discrepancy; worker sees note on their dashboard |
| 3c (Unverifiable) | Verifier | Screenshot is blurred/cropped; clicks 'Mark Unverifiable' | Record status = unverifiable; no income data changed; worker prompt to re-upload |

### 4.3 Flow: Worker Generates Shareable Income Certificate

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Worker | Navigates to 'Income Certificate', selects date range (e.g. Jan–Mar 2026) | Certificate Renderer fetches all verified earnings in range from Earnings Service |
| 2 | System | — | If fewer than 1 verified record exists in range, system blocks generation and shows: 'You need at least one verified shift in this period' |
| 3 | Worker | Clicks 'Generate Certificate' | Certificate Renderer produces a clean, printable HTML page: worker name, platform breakdown, total gross, total deductions, total net, verified badge per record, date range, and a FairGig reference number |
| 4 | Worker | Clicks 'Print / Save as PDF' | Browser print dialog opens; CSS print media query hides all navigation; document prints cleanly on A4 |

### 4.4 Flow: Anomaly Detection Service Flags Unusual Earnings

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | System (auto) | Worker has ≥ 8 earnings records; Earnings Service POSTs earnings history to Anomaly Service after each new shift log | Anomaly Service receives payload with all records for that worker |
| 2 | Anomaly Service | Runs statistical detection: Z-score on deduction_rate per platform per worker; checks for month-on-month net income drop > 30% | Returns JSON: array of flag objects `{ type, severity, human_readable_explanation, affected_records }` |
| 3 | System | Stores anomaly flags, displays on worker dashboard as a dismissible alert | Worker sees: 'Heads up: your Careem deduction rate jumped from 18% to 31% on March 14. This is unusual compared to your previous 90-day average.' |
| 4 | Judges (evaluation) | Call POST /detect directly with a crafted payload | Service responds within 3 seconds with at least one flag |

### 4.5 Flow: Worker Posts to Grievance Board

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Worker | Clicks 'Grievance Board', clicks 'Post Complaint' | Grievance Service renders form: Platform, Category (commission\|deactivation\|payment_delay\|other), Description (500 char max) |
| 2 | Worker | Submits complaint | Grievance Service saves complaint with status = open; triggers tag suggestion (basic keyword matching on category) |
| 3 | Advocate | Views complaint queue, reads submission | Advocate can add tags, cluster with similar complaints, change status to escalated or resolved |
| 4 | Advocate | Clusters this complaint with 3 others about 'Careem commission' | Grievance Service creates cluster record; advocate panel shows cluster count for this category/platform |

### 4.6 Flow: Advocate Views Analytics Panel

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Advocate | Logs in (role = advocate), navigates to 'Analytics Panel' | Analytics Service fetches pre-aggregated KPIs; never raw worker rows |
| 2 | System | — | Renders 4 widgets: (a) Commission Rate Trend by Platform over last 12 months; (b) Income Distribution by City Zone (anonymised, min k=5 workers per zone); (c) Top Complaint Categories this week; (d) Vulnerability Flag List: workers with >20% MoM income drop — shown as count, not names |
| 3 | Advocate | Clicks on a flagged zone to drill down | Analytics Service returns breakdown for that zone — still aggregate, no individual worker data exposed |
| 4 | Advocate | Exports vulnerability report | CSV download containing zone, platform, worker_count, median_income, pct_drop — no worker IDs or names |

### 4.7 Flow: CSV Bulk Import

| Step | Actor | Action | System Response |
|---|---|---|---|
| 1 | Worker | Downloads CSV template from dashboard | Earnings Service returns template with columns: date, platform, hours_worked, gross_earned, deductions, net_received |
| 2 | Worker | Fills template, uploads file | Earnings Service parses CSV, validates each row (type checks, non-negative values, date format YYYY-MM-DD) |
| 3 | System | — | Rows that fail validation are rejected with row number and reason; valid rows are imported atomically; import summary shown: X imported, Y rejected |
| 4 | Worker | Views dashboard | New records appear with verification_status = unverified; worker is prompted to upload screenshots for any/all of them |

---

## 5. User Stories & Acceptance Criteria (BDD)

All acceptance criteria use **Given / When / Then** format (Behaviour-Driven Development). Each criterion is independently testable.

---

### US-01: Worker Registration & Authentication

> As a gig worker, I want to create a secure account so that my earnings data is private and accessible only to me.

**Feature: Worker Registration & JWT Authentication**

---

**Scenario: Successful registration with valid credentials**

- **Given** a user is on the registration page and submits a valid unique email, a password meeting complexity rules (min 8 chars, 1 uppercase, 1 digit, 1 special character), and role = worker
- **When** the form is submitted
- **Then** the Auth Service creates the user record with the password stored as a bcrypt hash (cost factor ≥ 12)
- **And** the Auth Service returns an access token (JWT, 15-minute TTL) and a refresh token (7-day TTL) via HttpOnly Secure cookie
- **And** the frontend redirects to the Worker Dashboard
- **And** the dashboard shows zero earnings in empty state

---

**Scenario: Duplicate email rejected**

- **Given** a user submits the registration form with an email that already exists in the database
- **When** the form is submitted
- **Then** the Auth Service returns HTTP 409 Conflict
- **And** the frontend displays 'An account with this email already exists' — it does NOT reveal whether a password matches

---

**Scenario: Weak password rejected**

- **Given** a user submits a password shorter than 8 characters or missing required character classes
- **When** the form is submitted
- **Then** the Auth Service returns HTTP 422 Unprocessable Entity
- **And** the error message lists which specific rule(s) failed

---

**Scenario: Access token expiry forces refresh**

- **Given** a logged-in worker's 15-minute access token has expired but the refresh token is still valid
- **When** the worker makes any authenticated API request
- **Then** the Auth Service issues a new access token silently via the refresh endpoint
- **And** the original request is retried and succeeds without the user being logged out

---

**Scenario: Role enforcement — worker cannot access advocate endpoint**

- **Given** a user with role = worker holds a valid JWT
- **When** they call `GET /api/analytics/advocate-panel`
- **Then** the Analytics Service returns HTTP 403 Forbidden
- **And** no analytics data is returned in the response body

---

### US-02: Earnings Logger

> As a gig worker, I want to log each shift with full financial details so that I have a permanent, organised record of my income.

**Feature: Earnings Logger**

---

**Scenario: Valid shift logged successfully**

- **Given** a worker is authenticated and submits a shift with: platform = Careem, date = 2026-03-15 (not in future), hours_worked = 6.5, gross_earned = 4500, deductions = 810, net_received = 3690
- **When** the worker submits the form
- **Then** the Earnings Service saves the record and returns HTTP 201 Created
- **And** the record has verification_status = unverified
- **And** the worker's dashboard analytics recalculate and reflect the new shift
- **And** the record appears at the top of the worker's shift history

---

**Scenario: Future date rejected**

- **Given** a worker submits a shift with a date set to tomorrow or later
- **When** the form is submitted
- **Then** the Earnings Service returns HTTP 422
- **And** the message reads 'Shift date cannot be in the future'

---

**Scenario: Negative financial value rejected**

- **Given** a worker submits a shift where any of gross_earned, deductions, or net_received is negative
- **When** the form is submitted
- **Then** the Earnings Service returns HTTP 422
- **And** each invalid field is identified in the error response

---

**Scenario: Net received inconsistency warning**

- **Given** a worker submits a shift where net_received does not equal gross_earned minus deductions (tolerance: ± 1 PKR for rounding)
- **When** the form is submitted
- **Then** the Earnings Service saves the record but attaches a system note: 'Net received does not match gross minus deductions — please verify'
- **And** the discrepancy note is visible to both the worker and verifier

---

### US-03: CSV Bulk Import

> As a tech-savvy gig worker, I want to import multiple shifts at once from a CSV file so that I can migrate historical data without manual re-entry.

**Feature: CSV Bulk Import**

---

**Scenario: Valid CSV imported with partial validation errors**

- **Given** a worker uploads a CSV file containing 10 rows: 8 valid, 1 with a missing 'platform' field, 1 with a non-numeric hours_worked value
- **When** the file is submitted to `POST /earnings/import`
- **Then** the Earnings Service imports exactly 8 records (all-or-nothing per valid row, not per file)
- **And** the response body contains: `{ imported: 8, rejected: 2, errors: [{ row: 4, reason: 'platform is required' }, { row: 9, reason: 'hours_worked must be numeric' }] }`
- **And** the 8 imported records are visible on the worker's dashboard with status = unverified

---

**Scenario: Malformed CSV file rejected**

- **Given** a worker uploads a file with a .csv extension but the content is binary or non-UTF-8
- **When** the file is submitted
- **Then** the Earnings Service returns HTTP 400
- **And** no records are created

---

### US-04: Screenshot Verification

> As a gig worker, I want my uploaded earnings screenshots to be reviewed by a verifier so that my income record carries a verified badge trusted by landlords and banks.

**Feature: Screenshot Verification**

---

**Scenario: Verifier approves a matching screenshot**

- **Given** a verifier is authenticated, a worker's earnings record has verification_status = pending with an attached screenshot, and the screenshot figures match the worker-entered data
- **When** the verifier clicks 'Confirm'
- **Then** the Earnings Service updates verification_status = verified
- **And** the worker's dashboard badge for that record changes to 'Verified ✓'
- **And** the record becomes eligible for income certificate generation

---

**Scenario: Verifier flags a discrepancy without a note is rejected**

- **Given** a verifier attempts to submit a 'Flag Discrepancy' action without entering a note
- **When** the verifier clicks 'Submit Flag'
- **Then** the Earnings Service returns HTTP 422
- **And** the note field is highlighted as required
- **And** the record status is not changed

---

**Scenario: Worker cannot access another worker's screenshot**

- **Given** worker A is authenticated
- **When** they call `GET /earnings/{id}/screenshot` where the record belongs to worker B
- **Then** the Earnings Service returns HTTP 403 Forbidden
- **And** no file data is returned

---

### US-05: Income Analytics Dashboard (Worker View)

> As a gig worker, I want to see my earnings trends and how they compare to other workers in my city so that I can make informed decisions about my working patterns.

**Feature: Income Analytics Dashboard**

---

**Scenario: Weekly earnings chart renders with real data**

- **Given** a worker has at least 5 earnings records spanning at least 2 calendar weeks
- **When** the worker loads the dashboard
- **Then** the dashboard renders a bar chart with one bar per week
- **And** each bar represents the sum of net_received in that week
- **And** all values are derived from database records, not hardcoded

---

**Scenario: Effective hourly rate calculated correctly**

- **Given** a worker has logged 3 records: (net=3000, hours=6), (net=2400, hours=4), (net=1800, hours=3)
- **When** the worker views the effective hourly rate widget
- **Then** the widget displays PKR 560/hr (total net 7200 ÷ total hours 12.86 ≈ 560)
- **And** the calculation uses all records within the selected time period

---

**Scenario: City-wide median comparison uses seeded aggregate data**

- **Given** the database has been seeded with at least 50 worker records in Lahore in the 'delivery_rider' category
- **When** a Lahore delivery rider views the median comparison widget
- **Then** the widget shows the city-wide anonymised median net income for delivery riders in Lahore
- **And** the median is computed via a SQL aggregate query at request time, not a hardcoded constant
- **And** no individual worker's identity or earnings figures are exposed in the response

---

### US-06: Shareable Income Certificate

> As a gig worker, I want to generate a print-ready income certificate so that I can present verified proof of income to a landlord or bank without requiring them to use the FairGig platform.

**Feature: Shareable Income Certificate**

---

**Scenario: Certificate generated for date range with verified records**

- **Given** a worker has at least 2 verified earnings records within the selected date range of Jan 1 – Mar 31, 2026
- **When** the worker clicks 'Generate Certificate' for that range
- **Then** the Certificate Renderer returns an HTML page containing: worker full name, date range, per-platform earnings breakdown, total gross, total deductions, total net, a FairGig reference number, and a 'Verified by FairGig' badge on each verified record
- **And** the page includes a CSS `@media print` rule that hides all navigation and renders cleanly on A4 paper
- **And** unverified records are either excluded or clearly labelled 'Unverified — not counted in total'

---

**Scenario: Certificate generation blocked when no verified records exist**

- **Given** a worker selects a date range in which all earnings records have verification_status = unverified or pending
- **When** the worker clicks 'Generate Certificate'
- **Then** the Certificate Renderer returns HTTP 422
- **And** the UI displays: 'No verified earnings found in this period. Have your shifts verified first.'

---

### US-07: Anomaly Detection

> As a gig worker, I want the system to automatically flag unusual deductions or sudden income drops so that I can identify when a platform may be acting unfairly.

**Feature: Anomaly Detection Service**

---

**Scenario: Deduction rate spike detected**

- **Given** a worker has 10 earnings records on Platform X where deductions are consistently 18–20% of gross; a new record shows deductions at 31% of gross
- **When** the Anomaly Service receives the full earnings history via `POST /detect`
- **Then** the service returns a flag object with type = deduction_spike, severity = high
- **And** the human_readable_explanation field reads approximately: 'Your deduction rate on Platform X jumped from an average of 19% to 31% on [date]. This is 2.1 standard deviations above your historical average.'
- **And** the response is returned within 3 seconds

---

**Scenario: Month-on-month income drop flagged**

- **Given** a worker earned PKR 45,000 net in February and PKR 31,000 net in March (a 31% drop)
- **When** the Anomaly Service receives the earnings history
- **Then** the service returns a flag with type = income_drop, severity = medium
- **And** the explanation references the month names and percentage drop
- **And** the response includes affected_records listing the March record IDs

---

**Scenario: No anomalies returns clean response**

- **Given** a worker has 12 records with a stable ±5% deduction rate and no month-on-month drop exceeding 15%
- **When** the Anomaly Service receives this history
- **Then** the service returns HTTP 200 with an empty flags array
- **And** the response does not contain any false positives

---

### US-08: Grievance Board

> As a gig worker, I want to post platform complaints to a shared board so that advocates can identify systemic patterns I would never see as an individual.

**Feature: Grievance Board**

---

**Scenario: Worker posts a valid complaint**

- **Given** a worker is authenticated and fills in: platform = Bykea, category = commission, description = 'Commission increased from 15% to 22% with no notice on April 1'
- **When** the worker submits the complaint
- **Then** the Grievance Service saves the complaint with status = open
- **And** the complaint appears on the public-facing grievance board (anonymised — no worker name shown)
- **And** the advocate queue shows the new complaint

---

**Scenario: Complaint description exceeding 500 characters rejected**

- **Given** a worker submits a complaint with a description of 501 or more characters
- **When** the form is submitted
- **Then** the Grievance Service returns HTTP 422
- **And** the error message states the character limit
- **And** no record is created

---

**Scenario: Advocate clusters two complaints**

- **Given** an advocate is authenticated and two complaints share platform = Careem and category = deactivation
- **When** the advocate selects both complaints and clicks 'Cluster'
- **Then** the Grievance Service creates a cluster record linking both complaint IDs
- **And** the advocate analytics panel increments the cluster count for Careem > deactivation
- **And** both complaints show a 'Clustered' badge

---

**Scenario: Advocate escalates a cluster**

- **Given** an advocate views a cluster of 4 Bykea commission complaints
- **When** the advocate changes status to escalated
- **Then** the Grievance Service updates all 4 complaints in the cluster to status = escalated
- **And** the analytics panel shows the cluster in the 'Escalated' section

---

### US-09: Advocate Analytics Panel

> As a labour advocate, I want to see aggregate income and complaint data across the platform so that I can build an evidence-based case for systemic reform without compromising any individual worker's privacy.

**Feature: Advocate Analytics Panel**

---

**Scenario: Commission rate trend chart renders without exposing individual data**

- **Given** the database has been seeded with at least 30 earnings records across 3 platforms spanning 6 months
- **When** the advocate loads the commission rate trend widget
- **Then** the Analytics Service returns a time-series of average deduction_rate grouped by platform and calendar month
- **And** the API response contains only aggregate values: `{ platform, month, avg_deduction_rate, record_count }`
- **And** no worker ID, name, or individual record values appear in the response payload

---

**Scenario: Income distribution by city zone enforces k-anonymity minimum**

- **Given** a city zone has only 3 workers with earnings records (below the k=5 threshold)
- **When** the advocate queries income distribution for that zone
- **Then** the Analytics Service returns `{ zone: 'Gulberg', status: 'suppressed', reason: 'Insufficient data — fewer than 5 workers in this zone' }`
- **And** no income data is returned for that zone

---

**Scenario: Vulnerability flag list shows counts, not identities**

- **Given** 8 workers have a month-on-month net income drop exceeding 20%
- **When** the advocate loads the vulnerability flags widget
- **Then** the Analytics Service returns: `{ vulnerable_worker_count: 8, by_platform: [...], by_zone: [...] }`
- **And** no worker IDs, names, phone numbers, or individual earnings records appear in the response

---

## 6. Functional Requirements Matrix

| ID | Requirement | Service | Role(s) | Priority |
|---|---|---|---|---|
| FR-01 | JWT authentication with role management (worker / verifier / advocate) | Auth Service | All | P0 — Must Have |
| FR-02 | Token refresh without forcing re-login | Auth Service | All | P0 — Must Have |
| FR-03 | Shift log CRUD with full financial fields | Earnings Service | Worker | P0 — Must Have |
| FR-04 | CSV bulk import with per-row validation | Earnings Service | Worker | P1 — Should Have |
| FR-05 | Screenshot upload and storage reference | Earnings Service | Worker | P0 — Must Have |
| FR-06 | Verification queue with approve / flag / unverifiable actions | Earnings Service | Verifier | P0 — Must Have |
| FR-07 | Verification status displayed on worker profile and dashboard | Earnings Service / Frontend | Worker | P0 — Must Have |
| FR-08 | Weekly/monthly earnings trend chart | Earnings Service / Frontend | Worker | P0 — Must Have |
| FR-09 | Effective hourly rate widget | Earnings Service / Frontend | Worker | P1 — Should Have |
| FR-10 | Platform commission rate tracker (worker's own data) | Earnings Service / Frontend | Worker | P1 — Should Have |
| FR-11 | City-wide anonymised median comparison (from seeded aggregate data) | Analytics Service / Frontend | Worker | P0 — Must Have |
| FR-12 | Shareable income certificate HTML page (print-friendly) | Certificate Renderer | Worker | P0 — Must Have |
| FR-13 | Certificate blocks generation if no verified records in range | Certificate Renderer | Worker | P0 — Must Have |
| FR-14 | Anomaly detection: deduction spike (Z-score method) | Anomaly Service | System / Worker | P0 — Must Have |
| FR-15 | Anomaly detection: MoM income drop > 30% | Anomaly Service | System / Worker | P0 — Must Have |
| FR-16 | POST /detect documented endpoint for judge testing | Anomaly Service | Judges | P0 — Must Have |
| FR-17 | Grievance complaint CRUD (platform, category, description ≤ 500 chars) | Grievance Service | Worker | P0 — Must Have |
| FR-18 | Advocate complaint tagging and clustering | Grievance Service | Advocate | P1 — Should Have |
| FR-19 | Complaint escalation workflow (open → escalated → resolved) | Grievance Service | Advocate | P1 — Should Have |
| FR-20 | Advocate panel: commission rate trend chart (aggregate, by platform) | Analytics Service | Advocate | P0 — Must Have |
| FR-21 | Advocate panel: income distribution by city zone (k-anonymity ≥ 5) | Analytics Service | Advocate | P0 — Must Have |
| FR-22 | Advocate panel: top complaint categories this week | Analytics Service | Advocate | P0 — Must Have |
| FR-23 | Advocate panel: vulnerability flag list (>20% MoM drop, counts only) | Analytics Service | Advocate | P0 — Must Have |
| FR-24 | All inter-service API contracts documented (table or Postman collection) | All | Engineering | P0 — Must Have |
| FR-25 | Each service independently runnable with single command + README | All | Engineering | P0 — Must Have |

---

## 7. Out of Scope (v1)

The following features are explicitly excluded from FairGig v1.0. They are documented here to prevent scope creep during development. Any team member proposing to include an item from this list must first update this document with project lead sign-off.

| Out-of-Scope Feature | Rationale for Exclusion | Candidate for |
|---|---|---|
| Urdu / multilingual UI | Significant i18n engineering overhead; English-first meets competition demo requirements | v2 |
| Mobile native apps (iOS / Android) | Competition requires a web platform; React frontend is responsive but not native | v2 |
| Direct platform API integrations (Careem, Uber, Bykea) | Platforms do not expose public earnings APIs; screen scraping raises legal and reliability risk | v3 |
| Real-time push notifications (SMS, push, email) | Requires integration with notification providers; out of scope for demo | v2 |
| Payment processing or financial transactions | FairGig is a record and rights platform, not a fintech product | Not planned |
| AI/LLM-powered anomaly explanations | Z-score statistical method meets the spec; LLM integration is over-engineering for v1 | v2 |
| Worker-to-worker direct messaging | Adds social feature complexity; anonymous board is sufficient for v1 collective voice | v2 |
| Employer / platform-side portal | Platforms are the subject of scrutiny, not users of the system in v1 | v3 |
| GDPR / right-to-erasure automated tooling | Data deletion is a manual admin operation in v1; automated tooling required for production scale | v2 |
| Platform deactivation appeal automation | Complex workflow requiring platform cooperation; out of scope for v1 | Not planned |
| Machine-learning clustering for grievances | Keyword-based tagging is sufficient for v1 demo; ML clustering adds unjustified complexity | v2 |
| Subscription / freemium pricing model | No monetisation layer in v1; competition demo | Not planned |
| Real-time earnings dashboard (WebSocket) | REST polling every 30 seconds is sufficient for v1; WebSocket adds infra complexity | v2 |
| Document storage (NDA, contracts, agreements) | Out of core scope; FairGig focuses on earnings records | Not planned |
| Two-factor authentication (2FA / OTP) | JWT with bcrypt and HttpOnly cookies is sufficient for v1 security posture | v2 |

---

## 8. Constraints & Assumptions

### 8.1 Technical Constraints (from Competition Rules)

- Anomaly detection service: **Python FastAPI** (mandatory).
- At least one additional backend service must also be **Python FastAPI**.
- Grievance service: **Node.js** (mandatory).
- Frontend: **React or Angular**. No WordPress, no low-code.
- No Docker compulsion; each service independently runnable via single start command.
- All inter-service API contracts must be documented.
- City-wide median comparison must use **real aggregated seeded data** — not hardcoded constants.
- Income certificate page must be **print-friendly**.
- Anomaly detection API endpoint must accept **judge-supplied payloads** directly.

### 8.2 Product Assumptions

- Workers have access to a modern smartphone browser (Chrome/Firefox on Android).
- All currency values are in **Pakistani Rupee (PKR)**.
- Platforms supported in v1 (seeded data): Careem, Uber, Bykea, Foodpanda, Daraz, Rozee.pk.
- City zones are pre-defined static zones for Lahore, Karachi, Islamabad (seeded at DB init time).
- The minimum **k-anonymity threshold** for city zone analytics is **5 workers**.
- A 'month' boundary for MoM calculations is the calendar month (1st to last day).
- Screenshot files are stored on server local disk in v1; cloud object storage is a v2 concern.
- The anomaly service Z-score threshold for deduction spike is **≥ 2.0 standard deviations**.

---

## 9. Data Model Overview (Entity Summary)

Full schema DDL is defined in the Technical Architecture Document (Document 2). This section captures entities and their critical fields for PRD completeness.

| Entity | Key Fields | Notes |
|---|---|---|
| `users` | id, email (unique), password_hash, role (worker\|verifier\|advocate), city_zone, platform_primary, created_at | Passwords never stored in plaintext. Role enforced at API gateway level. |
| `earnings_records` | id, worker_id (FK), platform, shift_date, hours_worked, gross_earned, deductions, net_received, verification_status (unverified\|pending\|verified\|discrepancy\|unverifiable), screenshot_path, discrepancy_note, created_at | screenshot_path stores relative path only — not a publicly accessible URL. |
| `anomaly_flags` | id, worker_id (FK), flag_type, severity (low\|medium\|high), explanation, affected_record_ids (JSON array), created_at | Created by Anomaly Service; read by worker dashboard and verifier. |
| `grievances` | id, worker_id (FK), platform, category (commission\|deactivation\|payment_delay\|other), description (≤500 chars), status (open\|escalated\|resolved), cluster_id (FK nullable), tags (JSON array), created_at | Worker identity not shown on public board — only category and description. |
| `clusters` | id, label, created_by (advocate user_id), grievance_count, status, created_at | Clusters linked to grievances via cluster_id FK on grievances table. |
| `city_zones` | id, name, city, polygon (GeoJSON — v2), created_at | In v1, zone is a string label (e.g. 'Gulberg', 'DHA'). GeoJSON boundaries are a v2 feature. |

---

## 10. Privacy & Security Requirements

### 10.1 Data Privacy

- The Analytics Service must **NEVER** return individual worker records in aggregate API responses.
- City-zone analytics must enforce **k-anonymity with a minimum threshold of 5 workers**. Zones with fewer workers return a suppressed response.
- Grievances are displayed on the public board **anonymously** — the worker's name, phone, and ID are never exposed.
- Screenshot files must not be publicly accessible via a guessable URL. Access must be gated by an authenticated API endpoint with ownership check.

### 10.2 Authentication & Authorisation

- All passwords stored using **bcrypt with a minimum cost factor of 12**.
- JWT access tokens expire after **15 minutes**. Refresh tokens expire after **7 days**.
- Refresh tokens must be stored in **HttpOnly, Secure, SameSite=Strict cookies**.
- Every API endpoint must validate the JWT and check role before processing any request. Role enforcement is not optional for any endpoint.
- Cross-worker data access (a worker fetching another worker's earnings) must return **403, not 404**, to avoid leaking record existence.

### 10.3 Input Validation

- All financial values must be validated as **non-negative numbers server-side**, independent of frontend validation.
- All string inputs must be sanitised to prevent **XSS**. The grievance description field is the highest-risk input surface.
- File uploads must validate **MIME type server-side** (accept only image/jpeg, image/png, image/webp). File size limit: **5 MB**.
- CSV imports must validate encoding (**UTF-8 only**) and reject files exceeding **500 rows or 2 MB**.

---

## 11. Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 2026 | FairGig Engineering Team | Initial release. Full PRD covering all 7 user flows, 9 user story groups (BDD), FR matrix, OOS list, data model, and security requirements. |

---

*— End of Document —*

*FairGig PRD v1.0 | SOFTEC 2026 | FairGig Engineering*
