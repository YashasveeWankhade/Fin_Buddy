# FinBuddy 💰

**An agentic AI platform that teaches financial literacy to underserved users — and knows when to hand them to a human.**

FinBuddy assesses what someone actually knows about money, builds them a personalised
learning path, lets them practise banking, investing and fraud-spotting in safe
simulations, watches how they behave, and — when someone keeps getting stuck — escalates
them to a certified NGO mentor with a full context dossier.

**🔗 Live Demo:** _add your deployed URL here_

---

## Table of Contents

- [The Problem](#the-problem)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [The Agent System](#the-agent-system)
- [Core Loops](#core-loops)
- [Data Model](#data-model)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Testing](#testing)
- [Safety & Design Decisions](#safety--design-decisions)
- [Limitations & Roadmap](#limitations--roadmap)

---

## The Problem

Financial literacy apps assume you already understand money. They're written in English,
in jargon, for people with bank accounts. That excludes exactly the people who most need
help: first-generation bank users, informal and seasonal earners, and anyone one
predatory loan or phishing SMS away from disaster.

FinBuddy is built for that user:

- **Meets them in their language** — 6 languages, switchable mid-session, with audio for every lesson.
- **Starts where they are** — a dynamic assessment, not a fixed syllabus.
- **Teaches by doing** — practise a bank visit, a market crash, and a scam *before* meeting them for real.
- **Never leaves them stuck** — repeated failure summons a real human, with consent.

---

## Features

| Module | What it does |
|---|---|
| 🌏 **Multilingual onboarding** | Language chosen at signup, changeable any time. Profile → financial background → goals → consent. 18+ only. |
| 📝 **Dynamic assessment** | 8 questions selected *from the user's profile* (a street vendor gets budgeting/fraud; a salaried engineer gets compounding). Scores into 4 tiers: low → intermediate → advanced → expert. |
| 📚 **Adaptive learning** | A plan generated per tier and goal. Lessons can be **read or listened to** (browser TTS, in-language). Quizzes award/deduct coins and XP. |
| 🗺️ **Financial planner** | 2–3 **optional** plan archetypes (Conservative / Balanced / Growth) with real numbers. Not advice — you can follow one, adapt it, or ignore all of them. Plus a check-in calendar and a schemes/economy feed filtered to the user's profile. |
| 🏦 **Bank operations simulator** | A full back-office sim, not a slideshow: account opening (KYC, nominee, compliance), cash deposit, withdrawal, fixed deposit, and a deep loan journey (income → DTI → risk → comparable offers → sanction). Realistic disruptions get injected: name mismatches, counterfeit notes, signature failures, network lag, manager approvals. |
| 🛡️ **Fraud shield** | Paste any suspicious SMS/link → traffic-light verdict with the reasons. Plus an **in-app practice inbox** that plants real and fake messages; clicking a scam costs you coins. |
| 📈 **Stock simulator** | Tier-gated (advanced+). A simulated market with an agent-triggered **crash** to test your psychology. Panic-selling gets flagged and fed back into your lessons. |
| 🤝 **NGO mentor safety net** | Fail the same concept 3× and — *only with explicit consent* — a certified mentor gets a dossier and opens a chat. Revoking consent removes you from their queue instantly. |
| 💬 **Dual chat** | An always-on AI tutor (confidence-gated) and a separate human mentor line. |
| 🛠️ **Admin console** | NGO mentors are **provisioned by an admin only** — there is no public NGO signup, by design. |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python · FastAPI · SQLAlchemy |
| **Agents** | LangGraph (branching, stateful graphs — not linear chains) |
| **LLM** | Google Gemini (`gemini-2.5-flash`) — optional, with deterministic fallbacks |
| **Database** | PostgreSQL / Supabase (production) · SQLite (zero-config local dev) |
| **Graph DB** | Neo4j / Neo4j Aura (optional) |
| **Cache** | Redis / Upstash (optional) |
| **Frontend** | React 18 + Vite (JavaScript) · React Router · Browser SpeechSynthesis for TTS |
| **Auth** | JWT + bcrypt, role-based access control |
| **Deploy** | Vercel (frontend) · Render (backend) · Supabase (Postgres) — all free tier |

---

## Architecture

```
┌────────────────────── React + Vite SPA ───────────────────────┐
│  i18n (6 languages) · lessons + TTS · simulators · dual chat   │
│  NGO mentor portal · admin console                             │
└───────────────────────────┬────────────────────────────────────┘
                            │  JSON / JWT bearer
┌───────────────────────────▼────────────────────────────────────┐
│                    FastAPI  (53 endpoints)                     │
│                                                                │
│  routers/     12 routers — the API surface                     │
│  agents/      LangGraph graphs + Gemini + confidence gate      │
│  services.py  event log · wallet · behavior · NGO escalation   │
│  content*.py  lessons, questions, bank flows (pure data)       │
│  models.py    24 SQLAlchemy tables                             │
└──────┬─────────────────────────┬───────────────────────────────┘
       │                         │ best-effort projection
┌──────▼────────┐        ┌───────▼────────┐      ┌───────────────┐
│  PostgreSQL   │        │ Neo4j (opt.)   │      │ Gemini (opt.) │
│  source of    │        │ User→Concept   │      │ personalises  │
│  truth        │        │ struggle graph │      │ wording only  │
└───────────────┘        └────────────────┘      └───────────────┘
```

Two rules explain most of the codebase:

1. **Graceful degradation.** Neo4j, Redis and Gemini are *enrichments*. The relational
   DB and deterministic logic are the source of truth, so the app is fully functional
   with none of them configured.
2. **Events feed agents.** Every meaningful action writes an `Event` row. The behavior
   logic reads those signals to adapt lessons and trigger the human safety net.

---

## The Agent System

Six agent systems, built as **branching LangGraph state graphs** with conditional edges
and loops — not linear chains.

### 1. Assessment Graph — *who is this user?*
```
profile_analyzer → question_selector ⟲ (loops until 8) → finalize
```
Converts profession/income/stability into tags (`student`, `low_income`, `irregular`),
then loops the question bank picking the best tag-overlap questions.

### 2. Scoring Graph — *what do they know?*
```
grade → classify → ┬→ rec_low
                   ├→ rec_intermediate
                   ├→ rec_advanced
                   └→ rec_expert
```
Weighted scoring, then a **4-way fan-out** to tier-specific recommendations.

### 3. Learning Graph — *what should they learn next?*
```
context_loader → struggle_router ─┬→ standard_planner ─┐
                                  └→ remedial_planner ─┴→ personalize (Gemini)
```
Reads live struggle data. **Any concept failed 2+ times routes down the remedial branch**,
which prepends a "Focus Review" module targeting exactly those weak concepts. This is the
Behavior → Learning feedback loop.

### 4. Planner Graph — *how might they reach their goal?*
```
goal_analyzer → affordability_router ─┬→ two_plans   (irregular/seasonal income)
                                      └→ three_plans (stable income)
                                 both → disclaimer_gate
```
Irregular earners get conservative options only. The `disclaimer_gate` node is
**unskippable** — every response carries the not-financial-advice disclaimer.

### 5. Loan Assessment Graph — *what can they actually afford?*
```
analyze_income → assess_risk ─┬→ rate_low     (10.5%)
                              ├→ rate_medium  (13.5%)
                              └→ rate_high    (17.0%)
```
Computes disposable income, debt-to-income ratio, then branches on risk to build
comparable offers across tenures — and **explains why**, e.g. *"Your current obligations
already use most of your income, so we cannot responsibly add a new EMI."*

### 6. Bank Back-Office Sub-Agents
The bank sim is modelled as an operations floor, not screens:

| Agent | Responsibility |
|---|---|
| **Document Verification** | Clarity, name/DOB mismatch, expiry — returns a verdict *with confidence* |
| **Compliance** | PAN for large cash, AML declarations, nominee, age rules |
| **Scenario Manager** | The "game director" — difficulty, branch mood, which disruptions fire |
| **Behavior** | Scores every reaction → coins/XP + struggle signals |

---

## Core Loops

### The Behavior → Learning → Human loop

```
user fails a quiz / sim step / clicks a scam
                 │
                 ▼
     record_struggle(concept)   attempts += 1
                 │
                 ▼
        attempts >= 3 on one concept?
          ┌──────┴───────┐
          no            yes
          │              │
       nothing    has NGO consent?
                   ┌─────┴──────┐
                   no          yes
                   │            │
            AI-tutor       Open a mentor case with a DOSSIER:
            fallback        · weak concepts + attempt counts
                            · behavior profile (strengths/weaknesses)
                            · recent events and quiz scores
                            · language + literacy tier
```

Consent is re-checked **live on every mentor read** — flip it off in Settings and the
case vanishes from the mentor's queue immediately.

### The hallucination guard (confidence gate)

The AI chat is the only free-form generation surface, so every candidate reply is scored
against FinBuddy's own knowledge base *before* the user sees it:

```
relevance  = 0.6 × grounding       (does the QUESTION map to what we teach?)
           + 0.4 × answer_support  (does the ANSWER use our domain vocabulary?)
confidence = relevance × scope_safety      ← a MULTIPLIER, not an addend
```

Scope gates multiplicatively so an off-topic question **can't be rescued** by a
fluent, finance-flavoured answer.

| Level | Score | Action |
|---|---|---|
| 🟢 high | ≥ 0.66 | deliver as-is |
| 🟡 medium | ≥ 0.40 | deliver with a "verify this" caveat |
| 🔴 low | < 0.40 | **suppress the model's text**, serve a grounded answer instead |
| 🔴 prohibited | — | always deflect — never answers *"which stock should I buy?"* |

The score is **deterministic** — it never trusts the model's own self-reported certainty.
Confidence, level and caveat are stored on every message and shown as a badge.

---

## Data Model

**PostgreSQL — the source of truth (24 tables):**

| Group | Tables |
|---|---|
| Identity | `users`, `financial_profiles` |
| Consent & audit | `consents`, `events`, `tier_history` |
| Learning | `assessment_sessions`, `learning_plans`, `quiz_attempts`, `concept_struggles` |
| Behavior | `behavior_profiles` |
| Gamification | `wallets`, `wallet_transactions` |
| Planner | `suggested_plans`, `plan_checkins` |
| Simulators | `bank_sessions`, `fraud_checks`, `fraud_inbox`, `stock_holdings`, `stock_orders`, `market_state` |
| Humans | `chat_messages`, `ngo_profiles`, `mentor_assignments` |

**A design habit worth keeping:** nothing user-facing is ever overwritten. Plans are
*superseded*, consents are *appended*, tier changes are *recorded*. Agents reason over
histories, not snapshots.

**Neo4j** receives best-effort projections (`(:User)-[:STRUGGLED_WITH {attempts}]->(:Concept)`).
It is currently **write-only** — every context read comes from Postgres, and the graph is
mirrored relationally in `concept_struggles` so the app never depends on it.

---

## Project Structure

```
FinBuddy/
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   │   ├── graphs.py         # assessment, scoring, learning, planner graphs
│   │   │   ├── bank_agents.py    # document, compliance, loan, scenario-manager
│   │   │   ├── confidence.py     # hallucination guard
│   │   │   └── llm.py            # Gemini wrapper (graceful fallback)
│   │   ├── routers/              # 12 routers, 53 endpoints
│   │   ├── content.py            # lessons, question bank, plan archetypes
│   │   ├── content_bank.py       # detailed bank operation flows
│   │   ├── models.py             # 24 SQLAlchemy tables
│   │   ├── services.py           # events, wallet, behavior, escalation
│   │   ├── security.py           # JWT + bcrypt + RBAC
│   │   ├── config.py             # env-driven settings + prod guards
│   │   └── main.py               # app, CORS, health, rate limiting, seeds
│   ├── Dockerfile · Procfile · render.yaml
│   └── test_e2e.py               # 92 live endpoint checks
├── frontend/
│   ├── src/
│   │   ├── pages/                # 13 pages (user app, NGO portal, admin)
│   │   ├── api.js                # fetch wrapper (JWT + VITE_API_URL)
│   │   ├── i18n.js               # 6-language dictionaries
│   │   └── store.jsx             # auth context, language, TTS
│   └── vercel.json
└── infra/docker-compose.yml      # LOCAL DEV ONLY (Postgres/Neo4j/Redis)
```

---

## API Reference

53 endpoints. Interactive docs at `/docs` when running.

| Group | Endpoints |
|---|---|
| **Auth** | `POST /api/auth/signup` · `POST /api/auth/login` · `GET /api/auth/me` · `GET /api/auth/languages` |
| **Profile** | `GET /api/profile` · `PUT /api/profile/basic` · `PUT /api/profile/financial` · `PUT /api/profile/language` · `POST /api/profile/consent` · `GET /api/profile/consents` |
| **Assessment** | `POST /api/assessment/start` · `POST /api/assessment/submit` · `GET /api/assessment/history` |
| **Learning** | `GET /api/learning/plan` · `POST /api/learning/plan/regenerate` · `GET /api/learning/lesson/{id}` · `POST /api/learning/lesson/{id}/quiz` |
| **Planner** | `GET /api/planner/suggestions` · `POST /api/planner/plans/{id}/follow` · `.../dismiss` · `.../checkin` · `GET /api/planner/progress` · `GET /api/planner/updates` |
| **Bank sim** | `GET /api/bank/flows` · `POST /api/bank/{flow}/start` · `GET /api/bank/session/{id}` · `POST /api/bank/session/{id}/respond` · `GET /api/bank/behavior` |
| **Fraud** | `POST /api/fraud/check` · `GET /api/fraud/inbox` · `POST /api/fraud/inbox/{id}/react` |
| **Stocks** | `GET /api/sim/stocks/market` · `POST /api/sim/stocks/order` · `GET /api/sim/stocks/portfolio` |
| **Chat** | `POST /api/chat/ai` · `GET /api/chat/ai/history` · `POST /api/chat/ngo` · `GET /api/chat/ngo/history` · `GET /api/chat/ngo/status` |
| **Wallet** | `GET /api/wallet` · `GET /api/wallet/transactions` |
| **NGO portal** | `GET /api/ngo/cases` · `GET /api/ngo/cases/{id}` · `POST .../accept` · `POST .../message` · `GET .../messages` · `POST .../resolve` |
| **Admin** | `POST /api/admin/ngo` · `GET /api/admin/ngo` · `GET /api/admin/users` · `GET /api/admin/stats` |
| **Ops** | `GET /api/health` (liveness) · `GET /api/ready` (readiness + service status) |

---

## Getting Started

**Prerequisites:** Python 3.10+, Node 18+. *Nothing else* — no Docker, no database, no API key required to run it.

### Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python -m uvicorn app.main:app --port 8001
```

→ <http://localhost:8001/api/health> · interactive API docs at <http://localhost:8001/docs>

On first boot it creates all tables (SQLite: `backend/finbuddy.db`) and seeds the
admin + demo mentor accounts.

### Frontend

In a **second terminal**:

```bash
cd frontend
npm install
npm run dev
```

→ <http://localhost:5173> (Vite proxies `/api/*` to the backend on `:8001`, so no CORS issues locally)

### Seeded accounts

| Role | Username | Password | Lands on |
|---|---|---|---|
| Super admin | `admin` | `admin123` | Admin console |
| NGO mentor | `mentor_rahul` | `mentor123` | Mentor case queue |
| User | *sign up in the app* | — | Learning dashboard |

> Regular users sign up in-app (18+). **NGO mentors have no public signup** — the admin
> provisions them. Rotate these passwords via `SEED_*` env vars before any real deployment.

---

## Configuration

Everything is read from environment variables (or a local `backend/.env`). Copy
`backend/.env.example` to get started. **All of it is optional for local dev.**

| Variable | Required | Purpose |
|---|---|---|
| `ENVIRONMENT` | prod | `production` enables fail-fast security guards |
| `DATABASE_URL` | prod | `postgresql+psycopg2://…` (SQLite locally) |
| `JWT_SECRET` | prod | Signs auth tokens — must be strong |
| `CORS_ORIGINS` | prod | Comma-separated allowed frontend origins |
| `GEMINI_API_KEY` | no | LLM personalisation ([free key](https://aistudio.google.com/apikey)) |
| `NEO4J_URI` / `NEO4J_USER` / `NEO4J_PASSWORD` | no | Neo4j Aura graph projection |
| `REDIS_URL` | no | Must start with `redis://` or `rediss://` |
| `SEED_ADMIN_PASSWORD` / `SEED_MENTOR_PASSWORD` | no | Override the demo credentials |
| `VITE_API_URL` | prod (frontend) | Backend origin — baked in at build time |

**With a Gemini key**, the AI chat gives free-form answers and lesson titles are
personalised to the user's goal. **Without one**, everything still works via
deterministic grounded fallbacks. Either way, **scoring, tiering, plan maths,
simulations and escalations stay deterministic** — the LLM personalises wording, it
never makes decisions about users.

---

## Deployment

Fully deployable on **free tiers**: Supabase (Postgres) + Render (backend) + Vercel (frontend).

Deploy order: **Database → Backend → Frontend** — each step needs the previous one's URL.

### 1. Database → Supabase (free)

1. [supabase.com](https://supabase.com) → **New project**. Save the database password.
2. Click **Connect** (top bar) → choose **Session pooler** → copy the URI.
3. Turn it into your `DATABASE_URL` by adding the driver and SSL:

```
postgresql+psycopg2://postgres.<ref>:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require
          ^^^^^^^^^                                    ^^^^^^^^^^^^^^^^^^^^^^^^                  ^^^^^^^^^^^^^^^
          add driver                                   pooler host (IPv4)                        add SSL
```

> ⚠️ **Two traps that will break the deploy — get these right:**
> 1. **Use the Session pooler, not "Direct connection."** Supabase's direct host
>    (`db.<ref>.supabase.co`) is **IPv6-only**, and Render has no IPv6 egress — it
>    simply cannot reach it. The pooler host is IPv4.
> 2. **Add `+psycopg2`.** Supabase hands you a bare `postgresql://…`; SQLAlchemy
>    needs the driver named explicitly.

No SQL to run. Tables are created automatically on first boot, and the admin/mentor
accounts are seeded.

### 2. Backend → Render (free)

1. [render.com](https://render.com) → **New → Web Service** → connect this repo.
2. Configure:
   - **Root Directory:** `backend`
   - **Runtime:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
   - **Health Check Path:** `/api/health`
   - **Instance Type:** Free

   *(Or skip all of that: **New → Blueprint** and Render reads `backend/render.yaml`.)*

3. Add environment variables:

   | Key | Value |
   |---|---|
   | `ENVIRONMENT` | `production` |
   | `DATABASE_URL` | the Supabase pooler URL from step 1 |
   | `JWT_SECRET` | `python -c "import secrets;print(secrets.token_urlsafe(48))"` |
   | `CORS_ORIGINS` | *leave blank for now* — filled in step 3 |
   | `SEED_ADMIN_PASSWORD` | a strong password (**not** `admin123` — the repo is public) |
   | `GEMINI_API_KEY`, `NEO4J_*`, `REDIS_URL` | optional |

4. Verify `https://<backend>.onrender.com/api/health` → `{"status":"ok"}`, and
   `/api/ready` to confirm the database connected.

> ⏰ **Free-tier cold starts.** Render free services sleep after ~15 minutes idle. The
> next request wakes them, taking **~50 seconds**. The app is fine — it's just asleep.
> If the demo must feel instant, either upgrade the instance or ping `/api/health`
> periodically to keep it warm.

> 🛡️ The backend **refuses to boot** in production with SQLite, a default `JWT_SECRET`,
> or localhost CORS — by design. If it won't start, the logs name the exact problem.

### 3. Frontend → Vercel (free)

1. [vercel.com/new](https://vercel.com/new) → import the repo → **Root Directory = `frontend`**.
2. Add `VITE_API_URL` = your Render URL, e.g. `https://finbuddy-api.onrender.com`
   (**no trailing slash**).
3. Deploy → copy your Vercel URL.
4. **Go back to Render** → set `CORS_ORIGINS` to that exact Vercel URL → redeploy.

   *Skipping step 4 is the #1 cause of "works locally, broken in production" — the
   browser will block every request.*

`vercel.json` handles the SPA rewrite so deep routes like `/learn` survive a refresh.
HTTPS is automatic on all three platforms.

> `VITE_API_URL` is baked in **at build time** — if you change it, redeploy the frontend.

### Local full stack (optional)

```bash
docker compose -f infra/docker-compose.yml up -d   # Postgres + Neo4j + Redis
```
This compose file is **local development only** — production uses managed services.

---

## Testing

```bash
cd backend
python test_e2e.py     # needs the server running on :8001
```

**92 live HTTP checks** covering the full journey: signup, consent, assessment, tiering,
lessons, quiz failures → NGO escalation, planner adaptation on profile change, bank
simulation, fraud drills, stock gating, AI confidence gating, mentor workflow, consent
revocation, and admin provisioning — plus the error paths (401s, 403s, 409s, rate limits).

```
===== RESULT: 92 passed, 0 failed =====
```

---

## Safety & Design Decisions

These are deliberate. Please don't undo them casually.

- 🚫 **No real SMS/push phishing.** All fraud drills live in an **in-app simulated inbox**.
  Sending real fake-phishing texts would be legally fraught and would train users to
  distrust genuine notifications.
- 🚫 **No personalised investment advice.** FinBuddy is not a SEBI-registered adviser.
  The planner offers *educational archetypes* behind an unskippable disclaimer, and the
  chat's confidence gate deterministically deflects "which stock should I buy?".
- 🔒 **Consent is an audit trail, not a boolean.** Append-only records, re-checked live at
  every NGO data access, revocable instantly.
- 🔞 **18+ only.** Avoids guardian-consent obligations under India's DPDP Act.
- 🏦 **NGO accounts are admin-provisioned.** No public signup path — an open endpoint for
  people who see vulnerable users' financial data is an unacceptable risk.
- 📈 **The stock sim is simulated, not live.** A controllable market lets us *deliberately*
  trigger crashes to teach panic-selling — impossible with a real feed, and it avoids
  market-data licensing.
- 🧠 **The LLM never decides.** Tiering, scoring, plan maths and escalation are all
  deterministic and explainable.

---

## Limitations & Roadmap

Being honest about what isn't done:

- **Neo4j is write-only.** Projections are written, but every context read still comes
  from Postgres. Making the graph a real read source (multi-hop prerequisite reasoning
  for the mentor dossier) is the highest-value next step.
- **Rate limiting is in-process.** It resets per worker/instance — back it with Redis for
  multi-instance scale.
- **`create_all`, not Alembic.** Fine for a first deploy on an empty database; adopt
  Alembic once the live schema starts evolving.
- **Chat polls, not WebSockets.** 4-second polling is fine at this scale; a FastAPI
  WebSocket + Redis pub/sub would be the upgrade.
- **AI-generated lesson video** is stubbed (`video_available: false`) — text + TTS ship today.
- **Free-tier cold starts.** The demo backend sleeps after ~15 min idle on Render's free
  plan; the first request then takes ~50s to wake it. A paid instance removes this.

---

## License

MIT — see `LICENSE`.
