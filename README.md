# FlowCRM AI — AI-Assisted Sales CRM

<p align="center">
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Google_Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white" alt="Render" />
</p>

<p align="center">
  <b>Enterprise-grade, AI-powered B2B Sales CRM designed to eliminate lead qualification fatigue.</b><br/>
  Features an offline Gemini LLM inference engine analyzing multi-source usage telemetry into prioritized next best actions.
</p>

<p align="center">
  <a href="https://flowcrm-ai-mu.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Vercel_Frontend-blue?style=for-the-badge" alt="Live Demo" />
  </a>
  <a href="https://flowcrm-ai.onrender.com/" target="_blank">
    <img src="https://img.shields.io/badge/⚡_Live_API-Render_Backend-green?style=for-the-badge" alt="Live API" />
  </a>
</p>

---

## 🎥 Product Demo (75-Second Walkthrough)

https://github.com/user-attachments/assets/16910c1d-cb66-4188-b083-58fa29304c70

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Screenshots](#screenshots)
4. [Live Demo](#live-demo)
5. [Tech Stack](#tech-stack)
6. [Architecture](#architecture)
7. [Repository Structure](#repository-structure)
8. [Frontend Architecture](#frontend-architecture)
9. [Backend Architecture](#backend-architecture)
10. [API Documentation](#api-documentation)
11. [Database Design](#database-design)
12. [Authentication & Authorization](#authentication--authorization)
13. [Role-Based Access](#role-based-access)
14. [Data Flow Examples](#data-flow-examples)
15. [Environment Variables](#environment-variables)
16. [Local Development Setup](#local-development-setup)
17. [Production Build](#production-build)
18. [Deployment](#deployment)
19. [Testing](#testing)
20. [Error Handling](#error-handling)
21. [Security Considerations](#security-considerations)
22. [Performance Considerations](#performance-considerations)
23. [Design Decisions](#design-decisions)
24. [Challenges & Solutions](#challenges--solutions)
25. [Future Improvements](#future-improvements)
26. [Known Limitations](#known-limitations)
27. [Glossary](#glossary)
28. [License](#license)
29. [Contributing & Contributors](#contributing--contributors)

---

## Project Overview

**Problem it addresses:** A B2B SaaS sales team running free trials needs to know, at a glance, which trial accounts are worth a follow-up call, which need a nudge email, and which are ready for a demo or a pricing negotiation — instead of manually reading through login logs and activity history for every account.

**What it does:** FlowCRM AI centralizes customer/company records, shows them on a five-stage sales pipeline board, and surfaces a prioritized follow-up list per customer. A separate AI job reads each customer's trial engagement, past activity, and follow-up history, and asks Google Gemini to produce a single recommended next action (call, email, or meeting) with a priority, a confidence score, and an estimated conversion probability. That output is stored and shown alongside the customer's record.

**Intended users:** A sales **Manager** (sees the full pipeline and all companies) and individual **Sales Representatives** (see only the accounts assigned to them via a numeric rep ID).

**What's technically interesting about the implementation:**
- The AI recommendation step is a deliberately **offline, batch-style job** rather than an inline API call — it is run as a standalone Node script, not on every page load, which avoids hammering the LLM API on every dashboard refresh.
- The Gemini prompt (`backend/src/services/ai_service.js`) is a long, rule-heavy prompt that explicitly constrains the model's output to a fixed enum of actions (`CALL` / `EMAIL` / `MEETING`), a fixed priority scale, and a strict JSON schema, with a `validateRecommendation` function that sanitizes anything the model returns before it's saved.
- The pipeline board groups customers into five fixed stages purely in application code (the `getPipelineStages` service function buckets rows in JavaScript after a single SQL query), rather than five separate queries.

## Key Features

### CRM Management — **Implemented**
- Company/customer directory with industry, size, location, and an AI-derived score (`GET /api/dashboard/companies`)
- Full company detail view: contact info, trial status/usage, activity timeline, follow-up history, and the latest AI recommendation (`GET /api/dashboard/company/:customerId`)
- Client-side search/filter over the loaded companies list, with "show more / show less" pagination of the visible rows

### Sales Pipeline — **Implemented**
- Five-stage board (Lead, Trial, Demo Booked, Negotiation, Closed Won) built from `customers.current_stage`
- Manager view (all active customers) and Sales Rep view (filtered by `sales_rep_id`)
- Clicking a deal opens the company detail view; a stage's "View All" opens a dedicated stage page

### Follow-ups — **Implemented**
- Follow-up list driven by AI-generated recommendations with status `Pending`, sorted by priority then recency, limited to the top 5
- Per-follow-up action buttons for Call / Email / **Schedule Demo** / **Schedule Negotiation**
- Demo scheduling — **Implemented**: submits to a real backend endpoint (`POST /api/demo-bookings`) with duplicate-booking and missing-customer checks
- Negotiation scheduling — **Not implemented on the backend**: the form calls `POST /api/negotiation-meetings`, which does not exist as a route in this codebase, so submitting it will fail

### Dashboard — **Implemented**
- **Manager Dashboard:** Live aggregated telemetry displaying total active free trials (`16`), pipeline conversion rate (`12.5%`), aggregate revenue potential (`₹14,036`, dynamically computed from AI confidence scores × standard subscription rate), and active scheduled meetings (`9`).
- **Sales Representative Dashboard:** Dedicated role-based endpoint (`GET /api/dashboard/sales/:salesRepId`) computing rep-specific trial count, individual conversion percentage, quota progress tracking against monthly targets, and attributed scheduled meetings.

### User Roles — **Implemented**
- **Sales Manager:** Unrestricted oversight across all accounts, global pipeline velocity, and aggregate team revenue potential.
- **Sales Representative:** Account-partitioned access filtered by `sales_rep_id` across pipeline stages, attributed companies, and high-priority AI follow-ups.

### Activities — **Partially implemented**
- Activity timeline UI exists and renders per-customer activity from `getCompanyDetails`
- The standalone `Activities` page calls `GET /api/dashboard/activities`, which does not exist on the backend, so that page will always show its error state in the current codebase

### AI Recommendations — **Implemented (as an offline script, not an API-triggered feature)**
- `node test_ai.js` runs `generateRecommendations()`, which pulls every active customer, builds a detailed context object (trial data, demo/negotiation bookings, recent activity, follow-up history), sends it to Gemini, validates the JSON response, and stores it in `followup_recommendations`
- The dashboard only **reads** recommendations that already exist in the database; there is no "Generate recommendation" button or endpoint in the app itself

### AI Copilot Chat Widget — **Not implemented as AI** (UI mock)
- A floating chat widget exists and looks like an AI assistant, but its replies are hardcoded keyword-matched strings in `Copilot.jsx` (a code comment marks this as a placeholder: *"Replace this section with Gemini later"*). No LLM call is made from this component.

### AI-Generated Emails — **Not implemented** (UI mock)
- The "Generate Email" button opens a modal that always shows the same hardcoded example email text (`EmailModal.jsx`). No email content is actually generated.

### Reports & Insights — **Not implemented** (static mock UI, and not reachable in normal navigation)
- `SalesReports.jsx` renders hardcoded bar heights in elements literally classed `fake-chart`
- `Insights.jsx` renders two hardcoded example companies with fixed scores
- Neither page is imported/rendered from `App.jsx`'s active navigation for a Sales rep in a way a user can normally reach (see [Known Limitations](#known-limitations))

### Notifications — **Partially implemented**
- The bell icon opens a panel showing the top 3 pending follow-ups (real data, from `activitiesAPI.getFollowups`)
- There is no push/real-time delivery — it is a manual fetch on login

### Meetings — **Not implemented** (static mock UI)
- The dedicated "Meetings" page renders a hardcoded list of three example meetings; it is not wired to any API

## Screenshots

### 1. Sales Manager Overview
> **Executive Oversight:** Real-time ARR revenue potential (`₹14,036`), team conversion rate (`12.5%`), active scheduled meetings (`9`), and global 5-stage pipeline velocity across all enterprise accounts.

![Sales Manager Overview](docs/screenshots/dashboard-manager.png)

---

### 2. Sales Representative Execution (Rep 4 — David Miller)
> **Account Ownership & Quota Tracking:** Account-partitioned pipeline view with balanced deal distribution across all 5 stages, `20%` conversion rate, `50%` monthly quota progress, and assigned scheduled meetings.

![Sales Representative Pipeline](docs/screenshots/sales-rep-pipeline.png)

---

### 3. AI Next-Best-Action & Account Telemetry
> **Explainable AI Recommendations:** Offline Google Gemini batch inference engine analyzes customer usage telemetry (logins, streak, storage, feature adoption) to output prioritized follow-up recommendations with confidence scores and estimated conversion probabilities.

![Company Detail & AI Recommendation](docs/screenshots/company-detail-ai.png)

---

### 4. Integrated Demo Booking & Workflow Modal
> **Actionable Scheduling:** Direct one-click conversion from AI recommendations to scheduled calendar demo bookings with conflict prevention and live PostgreSQL state transitions.

![Schedule Demo Modal](docs/screenshots/demo-booking.png)

---

## Live Demo

- **Frontend Application:** [https://flowcrm-ai-mu.vercel.app/](https://flowcrm-ai-mu.vercel.app/) *(Deployed on Vercel)*
- **Backend REST API:** [https://flowcrm-ai.onrender.com/](https://flowcrm-ai.onrender.com/) *(Deployed on Render with Supabase PostgreSQL session pooling)*

### Quick Test Credentials (No signup needed):
- **Role: Sales Manager** $\rightarrow$ Click *"Manager"* to view global pipeline telemetry, live ARR revenue potential, and all enterprise accounts.
- **Role: Sales Representative** $\rightarrow$ Click *"Sales Representative"* and enter Rep ID: **`4`** (David Miller) to inspect the 100% populated 5-stage pipeline, `20%` conversion rate, and `50%` quota attainment. (Also test IDs `1` or `2` for alternate account distributions).

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | React 19, Vite | Fast dev server, component-based UI, no build-tool boilerplate |
| Frontend state | React `useState`/`useEffect` only | App is small enough that a dedicated state library wasn't needed |
| Styling | Plain CSS (`App.css`, `index.css`) + inline styles | No CSS framework or CSS-in-JS library is used |
| Backend | Node.js, Express 5 | Minimal, well-understood REST framework |
| Database | PostgreSQL via `pg` | Relational data (customers, trials, follow-ups) with real relationships between records |
| Database hosting | Supabase-hosted Postgres (per the project's environment configuration) | Managed Postgres with connection pooling |
| AI | Google Gemini (`@google/genai` SDK) | Generates structured, constrained JSON recommendations from a rules-heavy prompt |
| API style | REST (JSON over HTTP) | Simple `fetch`-based frontend integration |
| Auth | **None implemented** | See [Authentication & Authorization](#authentication--authorization) |
| CORS | `cors` npm package (open, no origin restriction) | Currently permissive; see [Security Considerations](#security-considerations) |
| Dev tooling | `nodemon` (backend), ESLint (frontend) | Auto-restart on change; lint rules for React |
| Version control | Git, GitHub | — |
| Deployment | Render (backend, per hardcoded URL) | Frontend hosting not verifiable from the repository |

The `openai` npm package is listed in `backend/package.json` but is never imported anywhere in the codebase — it is a dead dependency. The actual AI calls go through `@google/genai`, and the environment variable that holds the Google API key is (confusingly) named `OPENAI_API_KEY`.

## Architecture

```text
┌───────────────────────────┐
│      React Frontend       │
│         (Vite)            │
│  - Local component state  │
│  - No router library       │
└─────────────┬─────────────┘
              │ REST (fetch), JSON
              ▼
┌───────────────────────────┐
│      Express Backend      │
│  routes → controllers →   │
│         services          │
└─────────────┬─────────────┘
              │ SQL (node-postgres)
              ▼
┌───────────────────────────┐
│   PostgreSQL (Supabase)   │
└───────────────────────────┘

  Offline / manual process:
┌───────────────────────────┐        ┌────────────────────┐
│ node test_ai.js           │──────▶ │  Google Gemini API  │
│ (ai_service.js)           │◀────── │ (@google/genai)     │
└─────────────┬─────────────┘        └────────────────────┘
              │ writes recommendations
              ▼
┌───────────────────────────┐
│   PostgreSQL (Supabase)   │
└───────────────────────────┘
```

**Frontend responsibilities:** render UI, hold session/role state locally, call the REST API, format and display responses, show loading/error states per component.

**Backend responsibilities:** expose REST endpoints, run SQL queries against Postgres, shape the pipeline-stage grouping in application code, and (via the separate AI service) call Gemini and persist its output.

**API communication:** all real traffic is plain `fetch` calls to `https://ai-crm-83jh.onrender.com/api/...` (hardcoded), returning JSON. There is no GraphQL, no WebSocket, and no polling.

**Database interaction:** every service function uses parameterized SQL through a single shared `pg.Pool` instance (`backend/src/config/database.js`) — no ORM.

**Authentication flow:** none — see [Authentication & Authorization](#authentication--authorization).

**Important controller/service relationships:** every controller is a thin try/catch wrapper around one or more service functions; controllers never touch the database directly. `dashboard_controller.js` → `dashboard_service.js`; `demo_controller.js` → `demo_service.js`; the AI batch script (`test_ai.js`) calls `ai_service.js` directly with no controller layer.

## Repository Structure

```text
AI_CRM/
├── README.md                     # Generic Vite/setup instructions (superseded by this file)
│
├── backend/
│   ├── server.js                 # Entry point — loads dotenv, starts Express, listens on PORT
│   ├── list_models.js            # Standalone script: lists available Gemini models
│   ├── test_ai.js                # Standalone script: runs the AI recommendation batch job
│   ├── package.json
│   └── src/
│       ├── app.js                # Express app: CORS, JSON body parsing, route mounting
│       ├── config/
│       │   └── database.js       # pg.Pool connection using env vars
│       ├── routes/
│       │   ├── dashboard_routes.js
│       │   └── demo_routes.js
│       ├── controllers/
│       │   ├── dashboard_controller.js
│       │   └── demo_controller.js
│       └── services/
│           ├── dashboard_service.js   # All dashboard/pipeline/company SQL queries
│           ├── demo_service.js        # Demo booking creation + validation
│           └── ai_service.js          # Gemini prompt building, calling, validating, saving
│
└── frontend/
    ├── index.html
    ├── vite.config.js
    ├── package.json
    ├── public/
    │   ├── favicon.svg
    │   └── icons.svg
    └── src/
        ├── main.jsx               # ReactDOM root render
        ├── App.jsx                # All top-level state, view routing (no router library), layout
        ├── App.css / index.css
        ├── services/
        │   └── api.js             # fetch wrappers grouped by resource (companies, pipeline, etc.)
        ├── pages/
        │   ├── Login.jsx
        │   ├── Dashboard.jsx
        │   ├── Companydetail.jsx
        │   ├── StageDetail.jsx
        │   ├── Meetings.jsx        # Static mock data
        │   ├── Activities.jsx
        │   ├── Insights.jsx        # Static mock data, not routed in App.jsx
        │   ├── Settings.jsx
        │   └── sales/
        │       ├── SalesDashboard.jsx
        │       └── SalesReports.jsx  # Static mock charts
        ├── components/
        │   ├── layout/
        │   │   ├── Sidebar.jsx
        │   │   └── Navbar.jsx
        │   ├── dashboard/
        │   │   ├── Hero.jsx
        │   │   ├── StatCard.jsx
        │   │   ├── Pipeline.jsx
        │   │   ├── Followups.jsx
        │   │   ├── CompaniesTable.jsx
        │   │   └── DemoBookings.jsx
        │   └── overlays/
        │       ├── Drawer.jsx               # Company quick-view side panel
        │       ├── CompanyModal.jsx         # "Add Company" form (UI only, doesn't persist)
        │       ├── EmailModal.jsx           # Hardcoded example email (not AI-generated)
        │       ├── Copilot.jsx              # Chat widget with hardcoded replies
        │       ├── DemoBookingForm.jsx      # Real POST to /api/demo-bookings
        │       ├── NegotiationBookingForm.jsx  # Posts to a non-existent endpoint
        │       ├── NotifyPanel.jsx
        │       └── Toast.jsx
        └── ...
```

There is no `models/`, `migrations/`, `middleware/`, or `tests/` directory anywhere in the backend — those layers are not present in this codebase.

## Frontend Architecture

**Pages** are top-level views rendered conditionally from `App.jsx`'s local state (`activePage`, `pageView`) — there is **no routing library** (no `react-router-dom` in `package.json`); navigation is done entirely by setting state and re-rendering.

**Components** are split into `layout/` (sidebar, navbar), `dashboard/` (stat cards, pipeline board, tables), and `overlays/` (modals, drawers, the chat widget, toasts) — a reasonably clean separation by role.

**Services / API layer:** `src/services/api.js` exports grouped fetch helpers (`companiesAPI`, `pipelineAPI`, `activitiesAPI`, `meetingsAPI`, `salesAPI`, `statsAPI`, `demoBookingAPI`), all built on one shared `fetchAPI()` wrapper that sets JSON headers and throws on non-2xx responses. Several components (`Followups.jsx`, `DemoBookingForm.jsx`, `NegotiationBookingForm.jsx`) bypass this layer and call the deployed backend URL directly with `fetch(...)` instead of going through `api.js`.

**State management:** local component state only (`useState`/`useEffect`); no Redux, Zustand, or Context API usage found.

**Routing/navigation:** manual — `App.jsx` holds `activePage` (`"dashboard" | "meetings" | "activities" | "reports" | "settings"`) and a separate `pageView` object for drill-down views (`"stage"` or `"company"`). Note that the sidebar can set `activePage` to `"companies"`, which has **no matching render branch** in `App.jsx` — see [Known Limitations](#known-limitations).

**Role-based rendering:** `App.jsx` computes `isSales = user?.role === "sales"` and conditionally renders `SalesDashboard` vs. `Dashboard`, different sidebar nav items, and different placeholder text — purely on the client.

**Forms:** `CompanyModal` (add company/lead — UI only, no persistence), `DemoBookingForm` and `NegotiationBookingForm` (both use plain controlled `<input type="date">` / `<input type="time">` fields, no form library).

**Modals/overlays:** `Drawer` (company quick view), `CompanyModal`, `EmailModal`, `Copilot`, `Toast`, `NotifyPanel` — all conditionally rendered based on boolean state flags held in `App.jsx` and passed down as props.

**Error handling:** every data-fetching component (`Dashboard`, `Pipeline`, `CompaniesTable`, `Activities`, `Companydetail`, `Followups`) follows the same `loading` / `error` / data pattern with a "Retry" button that re-runs the fetch.

**Loading states:** simple text ("Loading dashboard...", "Loading pipeline...") rather than skeleton loaders or spinners.

**Data flow (for a typical read):**

```text
User Interaction
      ↓
React Component (e.g. Dashboard.jsx)
      ↓
API Service (services/api.js) or direct fetch()
      ↓
HTTP Request → https://ai-crm-83jh.onrender.com/api/...
      ↓
Express Route → Controller → Service
      ↓
PostgreSQL (via pg.Pool)
      ↓
JSON Response
      ↓
React useState update
      ↓
Conditional re-render (loading → data / error)
```

## Backend Architecture

**Server entry point:** `backend/server.js` — loads environment variables with `dotenv`, imports the configured Express app from `src/app.js`, and starts listening on `process.env.PORT || 5000`.

**Routes → Controllers → Services layering:**

```text
Route (Express Router)
  ↓
Controller (req/res handling, try/catch, HTTP status codes)
  ↓
Service (SQL queries, business rules, external API calls)
  ↓
PostgreSQL / Gemini API
```

- **Routes** (`dashboard_routes.js`, `demo_routes.js`) only map HTTP verbs + paths to controller functions.
- **Controllers** (`dashboard_controller.js`, `demo_controller.js`) parse `req.params`/`req.body`, call the matching service function, and translate results/errors into HTTP responses. They contain no SQL.
- **Services** (`dashboard_service.js`, `demo_service.js`, `ai_service.js`) contain all SQL queries (via the shared `pg.Pool`) and, in `ai_service.js`, all Gemini prompt construction and response validation.

**Middleware:** `cors()` (open, default config — allows all origins) and `express.json()` (parses JSON request bodies). No authentication middleware, no request logging middleware, no rate limiting, and no centralized error-handling middleware — each controller handles its own errors individually.

**CORS:** enabled globally with no origin restriction (`app.use(cors())`), meaning any website can call this API from a browser.

**Database layer:** a single shared `pg.Pool` (`src/config/database.js`), configured from five separate `DB_*` environment variables. All queries are parameterized (`$1`, `$2`, ...) — no raw string interpolation of user input was found in the SQL.

**Environment configuration:** loaded once via `dotenv` in `server.js` (and separately in the two standalone scripts, `test_ai.js` and `list_models.js`, which each call `require("dotenv").config()` themselves since they're run outside the Express app).

## API Documentation

All routes are mounted under `/api` in `src/app.js`. There is also an unprefixed health-check route.

### Health Check

```http
GET /
```
**Description:** Confirms the server is running.
**Response:** `Backend is running!` (plain text)

### Dashboard

#### Get Dashboard Statistics
```http
GET /api/dashboard/stats
```
**Description:** Aggregate stats for the manager dashboard — trial user count, follow-up count, estimated revenue, and a conversion rate computed from active subscriptions ÷ trial users.
**Response `200`:**
```json
{
  "trialUsers": 42,
  "conversionRate": 12.5,
  "revenuePotential": 8500,
  "meetings": 7
}
```
**Errors:** `500` — `{ "message": "Failed to fetch dashboard statistics." }`

*Note: revenue potential is computed as `SUM((estimated_conversion_probability / 100) * 999)` across all follow-up recommendations — the ₹999 figure is a hardcoded assumed premium plan price found in a code comment, not a configured price.*

#### Get Leads
```http
GET /api/dashboard/leads
```
**Description:** All customers, with a concatenated full name.
**Response `200`:** array of `{ "customer_id": 1, "company_name": "...", "full_name": "..." }`
**Errors:** `500`

#### Get Trial Users
```http
GET /api/dashboard/trial-users
```
**Description:** Customers that have an associated free-trial row.
**Response `200`:** array of `{ "customer_id": 1, "company_name": "...", "full_name": "..." }`
**Errors:** `500`

#### Get AI Recommendations
```http
GET /api/dashboard/recommendations
```
**Description:** All stored follow-up recommendations, newest first, joined with the customer's company/contact name.
**Response `200`:** array of
```json
{
  "recommendation_id": 10,
  "customer_id": 1,
  "company_name": "InnovateX",
  "first_name": "...",
  "last_name": "...",
  "recommended_action": "Call the customer to understand low trial usage.",
  "priority": "High",
  "reason": "...",
  "confidence_score": 82,
  "estimated_conversion_probability": 61,
  "recommended_timeframe": "Within 24 hours",
  "status": "Pending",
  "generated_at": "2026-01-14T10:00:00.000Z"
}
```
**Errors:** `500`
*Note: this only returns recommendations already generated by the offline `test_ai.js` script — this route does not trigger new generation.*

#### Get Pipeline Stages
```http
GET /api/dashboard/pipeline
GET /api/dashboard/pipeline/:salesRepId
```
**Description:** Active customers grouped into the five fixed pipeline stages. The `:salesRepId` variant filters to that rep's customers.
**Response `200`:** array of exactly 5 objects:
```json
[
  { "name": "Lead", "deals": [ { "customer_id": 1, "company": "...", "note": "..." } ] },
  { "name": "Trial", "deals": [] },
  { "name": "Demo Booked", "deals": [] },
  { "name": "Negotiation", "deals": [] },
  { "name": "Closed Won", "deals": [] }
]
```
**Errors:** `500`

#### Get Companies Table
```http
GET /api/dashboard/companies
```
**Description:** All customers with their latest AI-derived conversion score (0 if no recommendation exists yet).
**Response `200`:** array of `{ "id": 1, "name": "...", "industry": "...", "size": "...", "location": "...", "score": 61 }`
**Errors:** `500`

#### Get Company Details
```http
GET /api/dashboard/company/:customerId
```
**Description:** Full detail bundle for one customer — contact info, trial data, recent activity, follow-up history, and the latest AI recommendation.
**Response `200`:**
```json
{
  "customer": { "customer_id": 1, "company_name": "...", "trial_start_date": "...", "..." : "..." },
  "activities": [ { "activity_type": "LOGIN", "activity_time": "...", "details": "..." } ],
  "followupHistory": [ { "followup_type": "CALL", "followup_status": "COMPLETED", "followup_date": "...", "notes": "..." } ],
  "recommendation": { "recommended_action": "...", "priority": "High", "..." : "..." }
}
```
**Errors:** `500` with `{ "message": "Customer not found." }` when the customer doesn't exist — note this is returned as HTTP 500, not 404 (see [Error Handling](#error-handling))

#### Get Follow-ups
```http
GET /api/dashboard/followups
GET /api/dashboard/followups/:salesRepId
```
**Description:** Top 5 pending follow-up recommendations, ordered by priority (High → Medium → Low) then most recent.
**Response `200`:** array of
```json
{
  "id": 10,
  "customer_id": 1,
  "company": "InnovateX",
  "action": "MEETING",
  "note": "Schedule a product demo focused on collaboration features.",
  "time": "Within 2 days",
  "meeting_type": "DEMO",
  "priority": "High"
}
```
**Errors:** `500`

### Demo Bookings

#### Create Demo Booking
```http
POST /api/demo-bookings
```
**Request body:**
```json
{ "customer_id": 1, "demo_date": "2026-08-20", "demo_time": "11:00" }
```
**Response `201`:**
```json
{
  "message": "Demo booked successfully.",
  "booking": { "demo_id": 5, "customer_id": 1, "demo_date": "2026-08-20", "demo_time": "11:00:00", "created_at": "..." }
}
```
**Errors:**
- `400` — missing `customer_id`, `demo_date`, or `demo_time`
- `404` — `{ "message": "Customer not found." }`
- `409` — `{ "message": "A demo is already booked for this customer." }`
- `500` — `{ "message": "Failed to create demo booking." }`

### Endpoints referenced by the frontend that do **not** exist on the backend

The frontend's `services/api.js` and several components call the following, none of which have a matching Express route in this codebase. Calling them from the UI will fail with an HTTP error:

| Frontend call | Expected endpoint | Status |
|---|---|---|
| `companiesAPI.create/update/delete/getById/getByName` | `POST/PUT/DELETE /api/companies*` | Not implemented |
| `pipelineAPI.moveDeal` | `POST /api/dashboard/pipeline/move` | Not implemented |
| `activitiesAPI.getActivities` | `GET /api/dashboard/activities` | Not implemented |
| `meetingsAPI.getAll/create` | `GET/POST /api/meetings` | Not implemented |
| `statsAPI.getConversionRate` | `GET /api/conversion-rate/stats` | Not implemented |
| `demoBookingAPI.getAll` | `GET /api/demo-bookings` | Not implemented (only `POST` exists) |
| `NegotiationBookingForm` submit | `POST /api/negotiation-meetings` | Not implemented |
| `Followups.jsx` bookings fetch | `GET /api/negotiation-meetings` | Not implemented |

## Database Design

**Database technology:** PostgreSQL (accessed via the `pg` driver's connection pool).

No migration files, schema files, or ORM model definitions exist anywhere in the repository. The schema below was reverse-engineered entirely from the SQL queries in `dashboard_service.js`, `demo_service.js`, and `ai_service.js` — column names, joins, and filters are accurate to what the code queries, but constraint details (exact types, indexes, `NOT NULL`, defaults) could not be verified from the repository and would need to be confirmed against the live Supabase schema.

**Tables referenced in code:**

| Table | Key columns observed in queries |
|---|---|
| `customers` | `customer_id` (PK), `company_name`, `first_name`, `last_name`, `email`, `industry`, `company_size`, `country`, `current_stage`, `status`, `sales_rep_id`, `created_at` |
| `free_trials` | `customer_id` (FK), `trial_start_date`, `trial_end_date`, `trial_status`, `days_active`, `current_streak`, `total_logins`, `projects_created`, `collaborators_invited`, `storage_used_gb`, `premium_features_used` |
| `demo_bookings` | `demo_id` (PK), `customer_id` (FK), `demo_date`, `demo_time`, `created_at` |
| `negotiations` | `customer_id` (FK), `negotiation_date`, `negotiation_time`, `created_at` — read by the AI service; no implemented API route writes to this table |
| `activity_logs` | `customer_id` (FK), `activity_type`, `activity_time`, `details` |
| `followup_history` | `customer_id` (FK), `followup_type`, `followup_status`, `followup_date`, `notes` |
| `followup_recommendations` | `recommendation_id` (PK), `customer_id` (FK), `recommended_action`, `followup_type`, `meeting_type`, `priority`, `reason`, `confidence_score`, `estimated_conversion_probability`, `recommended_timeframe`, `status`, `generated_at` |
| `subscriptions` | `subscription_status` — counted for the conversion-rate stat; no query in the codebase joins it to `customers` by a visible foreign key, so its relationship to `customers` could not be verified from the repository |

```mermaid
erDiagram
    CUSTOMERS ||--o| FREE_TRIALS : has
    CUSTOMERS ||--o| DEMO_BOOKINGS : has
    CUSTOMERS ||--o{ NEGOTIATIONS : has
    CUSTOMERS ||--o{ ACTIVITY_LOGS : generates
    CUSTOMERS ||--o{ FOLLOWUP_HISTORY : receives
    CUSTOMERS ||--o{ FOLLOWUP_RECOMMENDATIONS : receives
```

## Authentication & Authorization

**Not implemented.** There is no login endpoint, no user table referenced anywhere in the backend, no password hashing, no session mechanism, and no token (JWT or otherwise) issued or verified anywhere in the codebase.

The **Login** page (`frontend/src/pages/Login.jsx`) is a role picker only:
- Clicking "Login as Manager" sets `{ role: "manager", id: null }` in React state — no request is sent anywhere.
- Entering a numeric "Sales Rep ID" and clicking "Login as Sales Rep" sets `{ role: "sales", id: <that number> }` in React state — again, no request is sent, and the number is never validated against any real sales-rep record.

That role/ID is then used purely to decide what the UI shows and which query-string parameter (`salesRepId`) is appended to certain API calls, so the pipeline and follow-up queries can filter by that ID **at the database level** — but nothing on the backend verifies that the caller is actually authorized to see that rep's data. Any client can request any `salesRepId`'s data directly against the API.

```text
Login screen
 ↓
User picks a role (and, for sales, types any number)
 ↓
Value stored in React state only (lost on page refresh)
 ↓
UI conditionally renders manager vs. sales views
 ↓
API requests optionally include salesRepId as a URL param
 ↓
Backend filters SQL by that ID with no verification of who is asking
```

## Role-Based Access

| Role | What the UI shows | What is actually enforced server-side |
|---|---|---|
| Manager | Full pipeline, all companies, all follow-ups, "Companies"/"Meetings"/"Activities"/"Settings" nav | Nothing — a manager session is just the absence of a `salesRepId` param |
| Sales Rep | Pipeline/follow-ups/companies filtered by the entered rep ID, "My Companies"/"My Meetings" labels | Nothing — the backend trusts whatever `salesRepId` is passed in the URL |

Permissions are a **presentation-layer convenience**, not a security boundary, in the current implementation.

## Data Flow Examples

### Viewing the manager dashboard
```text
Dashboard.jsx mounts
 ↓
statsAPI.getDashboardStats()
 ↓
GET /api/dashboard/stats
 ↓
dashboardController.getDashboardStats → dashboardService.getDashboardStats
 ↓
4 SQL queries (trial count, pending follow-ups, revenue estimate, active subscriptions)
 ↓
JSON { trialUsers, conversionRate, revenuePotential, meetings }
 ↓
React state → StatCard components render
```

### Viewing a company's detail page
```text
User clicks a company row / pipeline deal
 ↓
App.jsx: viewCompany(customer_id) → pageView = { type: "company", customer_id }
 ↓
CompanyDetail.jsx mounts, calls companiesAPI.getCompanyDetails(customerId)
 ↓
GET /api/dashboard/company/:customerId
 ↓
4 SQL queries (customer+trial join, activity_logs, followup_history, latest recommendation)
 ↓
JSON { customer, activities, followupHistory, recommendation }
 ↓
React renders contact info, trial status, usage stats, activity timeline, AI recommendation
```

### Scheduling a demo (the one real write-path in the app)
```text
User clicks "Schedule Demo" on a MEETING/DEMO follow-up
 ↓
DemoBookingForm.jsx collects date + time
 ↓
POST /api/demo-bookings { customer_id, demo_date, demo_time, sales_rep_id }
 ↓
demoController.createDemoBooking → demoService.createDemoBooking
 ↓
Checks customer exists → checks no existing booking → INSERT INTO demo_bookings
 ↓
201 response with the created booking
 ↓
onSuccess() callback re-fetches the follow-up list
```

### Generating AI recommendations (offline process, not triggered from the UI)
```text
Developer runs: node test_ai.js
 ↓
ai_service.generateRecommendations()
 ↓
DELETE FROM followup_recommendations (dev-only reset, per code comment)
 ↓
For each active customer: gather trial/demo/negotiation/activity/history context
 ↓
Build a long rules-based prompt → call Gemini (gemini-3.5-flash-lite) with retry logic
 ↓
Parse + validate the JSON response (clamp scores, enforce enums)
 ↓
INSERT INTO followup_recommendations
 ↓
Dashboard's GET /api/dashboard/recommendations and /followups later read these rows
```

## Environment Variables

| Variable | Purpose | Required |
|---|---|---|
| `PORT` | Backend HTTP server port | No — defaults to `5000` |
| `DB_HOST` | PostgreSQL host | Yes |
| `DB_PORT` | PostgreSQL port | Yes |
| `DB_DATABASE` | PostgreSQL database name | Yes |
| `DB_USER` | PostgreSQL user | Yes |
| `DB_PASSWORD` | PostgreSQL password | Yes |
| `OPENAI_API_KEY` | **Actually a Google Gemini API key**, used by the `@google/genai` client in `ai_service.js` / `list_models.js` | Yes, for AI features |

No `.env.example` file exists in the repository. **Recommended addition:**

```env
PORT=5000
DB_HOST=your-db-host
DB_PORT=5432
DB_DATABASE=your-db-name
DB_USER=your-db-user
DB_PASSWORD=your-db-password
OPENAI_API_KEY=your-gemini-api-key
```

> ⚠️ A working `backend/.env` with real credentials exists in the project source and is correctly excluded by `backend/.gitignore` (`.env` was never committed to git history — verified against the full commit log). If those credentials have ever left your local machine (e.g. shared in a zip archive, chat log, or ticket), rotate the database password and the Gemini API key before publishing this repository.

The frontend has **no environment variables** — its API base URL is hardcoded directly in `src/services/api.js`.

## Local Development Setup

**Prerequisites:** Git, Node.js, npm, and access to a PostgreSQL database (the project was built against Supabase).

**1. Clone**
```bash
git clone https://github.com/Shubhamita2005/AI_CRM.git
cd AI_CRM
```

**2. Backend**
```bash
cd backend
npm install
# create a .env file (see Environment Variables above)
npm run dev      # nodemon, auto-restarts on change
# or: npm start   # plain node
```
The backend listens on `http://localhost:5000` by default (or `PORT` if set).

**3. Frontend**
```bash
cd frontend
npm install
npm run dev
```
Vite's dev server runs on `http://localhost:5173` by default.

**4. Point the frontend at your local backend**

The frontend currently hardcodes the deployed Render URL in `src/services/api.js`:
```js
const API_BASE_URL = "https://ai-crm-83jh.onrender.com/api";
```
To run against your local backend instead, temporarily change this to `http://localhost:5000/api` (and similarly update the direct `fetch()` calls in `Followups.jsx`, `DemoBookingForm.jsx`, and `NegotiationBookingForm.jsx`, which also hardcode the same Render URL rather than importing `API_BASE_URL`).

**5. (Optional) Generate AI recommendations**
```bash
cd backend
node test_ai.js
```
Requires `OPENAI_API_KEY` (Gemini key) and a populated `customers` table.

## Production Build

```bash
cd frontend
npm run build
```
This runs `vite build`; the production-ready static assets are output to `frontend/dist/`. `npm run preview` serves that build locally for a final check. The backend has no build step — `npm start` runs `server.js` directly with plain Node.

## Deployment

**Backend:** deployed to **Render** at some point (confirmed by the hardcoded `https://ai-crm-83jh.onrender.com` in the frontend source — not by a `render.yaml` or similar config file, since none exists in the repo). Deployment there was most likely done by connecting the GitHub repository directly through Render's dashboard, with `npm install` as the build command and `npm start` as the start command, and the same environment variables listed above configured in Render's dashboard.

**Frontend:** no deployment configuration (Vercel, Netlify, GitHub Pages, etc.) exists in the repository — frontend hosting could not be verified from the repository. To deploy it, build with `npm run build` and serve the `frontend/dist/` output from any static host, after updating `API_BASE_URL` to point at the deployed backend and (for a real deployment) restricting the backend's CORS policy to that frontend's origin instead of the current open configuration.

**Environment variables in production:** same six variables listed in [Environment Variables](#environment-variables) must be set on whatever platform hosts the backend.

## Testing

**Automated tests are not currently included.** No test files, no test runner (Jest, Vitest, Mocha, etc.), and no `test` script beyond the default placeholder were found in either `package.json`.

**Realistic testing roadmap:**
- Unit tests for `dashboard_service.js` and `demo_service.js` using a test database or a mocked `pg.Pool`
- Unit tests for `ai_service.js`'s `validateRecommendation()` function, since it has clear, testable input/output rules
- Integration tests for each Express route using `supertest`
- Component tests for the loading/error/data states that recur across `Dashboard.jsx`, `Pipeline.jsx`, `CompaniesTable.jsx`, and `Activities.jsx`
- A smoke test for `POST /api/demo-bookings`, since it's the app's only real write path today

## Error Handling

**Backend:** every controller wraps its service call in `try/catch`, logs the error to the console, and returns a JSON `{ message: "..." }` body. Most failures return `500`; `demo_controller.js` is the one place with differentiated status codes (`400` validation, `404` not found, `409` conflict, `500` fallback). `getCompanyDetails` is a notable inconsistency: when a customer isn't found, the service throws `Error("Customer not found.")`, but the controller's catch block always responds with `500`, so this "not found" case is surfaced as a server error rather than a proper `404`.

**Frontend:** the shared `fetchAPI()` helper throws on any non-`2xx` response; every data-fetching component catches that in a `try/catch`, sets an `error` string in state, and renders a "Retry" button that re-invokes the fetch. There is no global error boundary or toast-based error reporting — errors are shown inline, per component.

**Loading states:** simple conditional text per component (no shared spinner component).

## Security Considerations

**What's actually present:**
- CORS is enabled (though with no origin restriction — see below)
- All SQL queries use parameterized placeholders (`$1`, `$2`, ...), which protects against classic SQL injection
- Environment variables are used for all database and API credentials (not hardcoded in source)
- `.env` is listed in `backend/.gitignore` and was confirmed absent from the entire git history

**What's not present:**
- No authentication of any kind (see [Authentication & Authorization](#authentication--authorization))
- No authorization checks — any client can query any `salesRepId`'s or any customer's data
- CORS has no origin allow-list — `app.use(cors())` accepts requests from any website
- No input validation library (e.g. `zod`, `joi`) — the only manual validation is the presence check in `demo_controller.js`
- No rate limiting or request throttling
- No HTTPS enforcement in application code (this is typically handled by the hosting platform, e.g. Render)
- No password hashing anywhere, because no passwords are ever collected

**Security Improvements (realistic next steps):**
1. Add real authentication (e.g. email/password with `bcrypt` hashing, or a magic-link flow) and issue a signed session/JWT
2. Restrict CORS to the deployed frontend's exact origin
3. Add server-side authorization so a sales rep's token — not a client-supplied URL parameter — determines which `salesRepId` their queries are scoped to
4. Add request body validation (e.g. `zod`) on all `POST` endpoints
5. Add a rate limiter (e.g. `express-rate-limit`) to the public API
6. Rotate the database and Gemini credentials found in the local `.env`, since they were exposed outside of git in the process of preparing this project for review

## Performance Considerations

**What's actually present:**
- `getPipelineStages` and `getCompaniesTable` each run a single SQL query and do any further grouping/filtering in JavaScript, avoiding N+1 query patterns
- The frontend companies table paginates the *rendered* rows client-side in batches of 5 ("Show More" / "Show Less") after receiving the full list
- The AI batch job adds a 5-second delay between customers specifically to avoid hitting Gemini rate limits, with retry/backoff (50-second wait) on `429`/`503` responses

**What's not present:** no server-side pagination (`GET /api/dashboard/companies` always returns every row), no caching layer, no memoization of derived UI values, no code-splitting/lazy-loading of routes, and no database indexes could be confirmed since no schema file exists in the repo.

**Potential Improvements:**
- Add `LIMIT`/`OFFSET` (or keyset) pagination to the companies, leads, and recommendations queries
- Add indexes on `customers.sales_rep_id`, `customers.current_stage`, and `followup_recommendations.customer_id`, which are filtered/joined on in nearly every query
- Cache dashboard stats for a short TTL, since they're recomputed from scratch on every page load
- Lazy-load the `sales/` page bundle, since sales-rep-only code currently ships to every user

## Design Decisions

**Why React + Vite:** a component-based UI fits the CRM's many small, repeated pieces (stat cards, deal cards, follow-up cards); Vite was chosen over Create React App for its faster dev-server start and HMR.

**Why Express:** a minimal, unopinionated framework was sufficient for a project with a handful of read-heavy endpoints and one write endpoint — no need for a heavier framework (NestJS, etc.) at this scale.

**Why REST over GraphQL:** the data-fetching needs per screen are fixed and small (a handful of endpoints), so REST's simplicity outweighed GraphQL's flexibility for this project's scope.

**Why PostgreSQL:** the domain is inherently relational — customers relate to trials, demo bookings, activity logs, and recommendations — which maps naturally onto foreign-key relationships and joins, as seen throughout `dashboard_service.js`.

**Why separate frontend/backend folders (not a monorepo tool):** simple two-package layout, each with its own independent `package.json`/`node_modules`, avoids the overhead of a monorepo tool for a project this size.

**Why a route → controller → service layering on the backend:** keeps SQL out of request-handling code, making each service function independently reusable (e.g. `getFollowups` is called both from a manager route and a sales-rep route with the same underlying function).

**Why the AI recommendation step is a separate offline script rather than an API call:** generating a recommendation for every customer means one Gemini call per customer (with retry/backoff logic and deliberate delays to respect rate limits) — running that synchronously inside a web request would make that request extremely slow and fragile. Running it as a batch job that populates a table, which the API then reads from, keeps the user-facing endpoints fast and simple.

## Challenges & Solutions

**Challenge:** Multiple pipeline stages needed to be derived from customers scattered across a single table.
**Solution:** `getPipelineStages` runs one SQL query for all active customers (optionally filtered by rep), then buckets them into five fixed stage objects in application code.
**Result:** One round-trip to the database regardless of how many stages exist, at the cost of doing the grouping in JavaScript instead of SQL.

**Challenge:** Constraining an LLM to return a strictly-typed, predictable JSON object for a business-critical recommendation (rather than free text).
**Solution:** A long, explicit prompt enumerates every allowed value for `followup_type`, `meeting_type`, and `priority`, with worked examples of correct vs. incorrect output; a `validateRecommendation()` function then clamps/repairs anything the model still gets wrong (e.g. out-of-range confidence scores, invalid enum values) before it's persisted.
**Result:** The `followup_recommendations` table only ever contains values the rest of the app already knows how to render, even if Gemini occasionally returns malformed output.

**Challenge:** Gemini API rate limits (`429`) and transient service errors (`503`) during a batch run over many customers.
**Solution:** `callOpenAI()` retries up to 3 times with a 50-second wait on those specific error codes, and the outer loop adds a flat 5-second delay between customers.
**Result:** The batch job degrades gracefully instead of aborting entirely on the first rate-limit hit — though a failed customer after 3 retries is simply logged and skipped, not retried on a later run.

**Challenge:** Giving Manager and Sales Rep users different views of the same underlying data without a real authentication system in place yet.
**Solution:** A lightweight client-side role state plus an optional `:salesRepId` route parameter that the SQL layer filters on.
**Result:** The distinct-views feature works end-to-end for the happy path, but — as documented above — it is not a security boundary in its current form.

## Future Improvements

- Real authentication (login with verified credentials, hashed passwords, and a session or JWT)
- Server-side authorization tied to the authenticated user, not a client-supplied ID
- Implement the missing endpoints the frontend already expects: company create/update/delete, negotiation-meeting booking, a real activities feed, deal-stage movement, and a `GET` for demo bookings
- Wire the AI Copilot chat widget and the "Generate Email" modal to actual Gemini calls (both are currently mocked)
- Trigger AI recommendation generation from an API endpoint (or a scheduled job) instead of a manually-run script
- Replace client-side-only pagination/search with server-side pagination, filtering, and search
- Add automated tests (unit, integration, and component-level)
- Add a real-time or push-based notification system instead of the current fetch-on-login panel
- Add audit logging for follow-up status changes and demo/negotiation bookings
- Fix the `activePage === "companies"` navigation gap so that sidebar item renders a page
- Add a `.env.example` and restrict CORS to known origins

## Known Limitations

- **No authentication or authorization** — anyone with the API URL can read or (for the one write endpoint) write data
- **CORS is fully open** (`app.use(cors())` with no origin restriction)
- **Several frontend features call backend endpoints that don't exist** — company create/update/delete, negotiation booking, activities feed, meeting CRUD, conversion-rate stats, and demo-booking listing will all fail if used (full list in [API Documentation](#api-documentation))
- **The "Companies" sidebar item has no matching page** in `App.jsx`'s render logic — clicking it shows a blank content area
- **The AI Copilot chat and the "Generate Email" modal are UI mocks**, not connected to any LLM
- **The Meetings, Insights, and Sales Reports pages show static, hardcoded example data**, not real data; the Insights page additionally isn't reachable through normal navigation
- **`getCompanyDetails` returns HTTP 500 instead of 404** when a customer ID doesn't exist
- **No automated tests**
- **No `.env.example`**, and no database migration/schema files (the schema in this document was reverse-engineered from queries)
- **The `openai` npm dependency is installed but unused**
- **No pagination on list endpoints** — `companies`, `leads`, and `trial-users` always return every row
- The Sales Rep "login" accepts any numeric ID with no check that it corresponds to a real rep

## Glossary

| Term | Meaning in this project |
|---|---|
| Lead | A customer who has not necessarily started a free trial yet |
| Trial | A customer currently in an active free-trial period |
| Pipeline | The five ordered stages a customer moves through: Lead → Trial → Demo Booked → Negotiation → Closed Won |
| Follow-up | A recommended next action (Call, Email, or Meeting) for a specific customer |
| Recommendation | The AI-generated follow-up suggestion, including priority, confidence score, and estimated conversion probability |
| Demo Booked | Pipeline stage indicating a product demonstration meeting has been scheduled |
| Negotiation | Pipeline stage / meeting type covering pricing, contract, or commercial discussions |
| Sales Rep ID | A numeric identifier entered at login that scopes a sales rep's view to their assigned customers |
| Conversion Probability | The AI's estimated likelihood (0–100) that a customer eventually becomes a paying subscriber |

## License

No license has currently been specified in this repository.

## Contributing & Contributors

### 👥 Contributors
FlowCRM AI was built collaboratively end-to-end by:
- Parthiv Ghosh ([@gitsparthiv](https://github.com/gitsparthiv))
- Shubhamita ([@Shubhamita2005](https://github.com/Shubhamita2005))

### Contributing Guidelines
This project is set up as a straightforward personal/portfolio repository. To contribute:

1. Fork the repository
2. Create a branch for your change (`git checkout -b feature/your-change`)
3. Make your changes
4. Commit with a clear message (`git commit -m "Add X"`)
5. Open a pull request describing what changed and why