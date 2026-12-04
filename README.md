<div align="center">

# NIRMAAN

### Discover | Validate | Build

**The AI operating system for student innovation.**

Find opportunities that fit your skills. Understand why they fit. Assemble complementary teams, screen ideas for prior work, and move from discovery to application with confidence.

[![Live Demo](https://img.shields.io/badge/Live-Demo-087E8B?style=for-the-badge)](https://3-7-53-250.sslip.io/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/shauryasinghal/NIRMAAN)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![AI](https://img.shields.io/badge/AI-MiniLM%20%7C%20pgvector-6554C0)

**DISCOVER → UNDERSTAND → BUILD → VALIDATE → APPLY → IMPROVE**

[Features](#05-key-features) · [Architecture](#08-system-architecture) · [AI engines](#09-opportunity-recommender) · [Quick start](#18-quick-start) · [Evaluation](#21-ai-evaluation) · [Team](#24-team-and-acknowledgements)

</div>

---

> [!NOTE]
> This documentation describes the implementation recorded in the November 2026 final project report and supplied repository README. The current remote source, live interface, configuration files and CI status could not be independently inspected during this documentation revision. The demo URL is supplied by the team; its availability and hosting topology are not certified here. Screenshots in this revision are team-supplied captures dated 4 December 2026; they document the visible interface, not independently verified production behavior.

## Contents

1. [Overview](#01-overview)
2. [Problem statement](#02-problem-statement)
3. [Our solution](#03-our-solution)
4. [What makes NIRMAAN different](#04-what-makes-nirmaan-different)
5. [Key features](#05-key-features)
6. [End-to-end workflow](#06-end-to-end-workflow)
7. [Application screenshots](#07-application-screenshots)
8. [System architecture](#08-system-architecture)
9. [Opportunity recommender](#09-opportunity-recommender)
10. [AI team builder](#10-ai-team-builder)
11. [Originality checker](#11-originality-checker)
12. [Generative AI and assistant](#12-generative-ai-and-assistant)
13. [Technology stack](#13-technology-stack)
14. [Database architecture](#14-database-architecture)
15. [Security architecture](#15-security-architecture)
16. [API reference](#16-api-reference)
17. [Repository structure](#17-repository-structure)
18. [Quick start](#18-quick-start)
19. [Environment configuration](#19-environment-configuration)
20. [Testing and CI/CD](#20-testing-and-cicd)
21. [AI evaluation](#21-ai-evaluation)
22. [Deployment](#22-deployment)
23. [Limitations and roadmap](#23-limitations-and-roadmap)
24. [Team and acknowledgements](#24-team-and-acknowledgements)
25. [License and documentation](#25-license-and-documentation)

## 01 Overview

NIRMAAN is a student-centric web platform that connects opportunity discovery, explainable ranking, team formation, semantic idea screening and application tracking. Its mission is to make the decisions between finding an opportunity and participating in it more informed, transparent and accessible.

It serves students exploring hackathons, internships, competitions and innovation programs; team leads seeking complementary skills; reviewers evaluating flagged ideas; and administrators overseeing access and catalog operations.

### Platform overview

Landing page presenting the Discover, Validate and Build workflow. The example fit and originality signals are illustrative, not live data.

![Platform overview](docs/screenshots/landing-page.png)

*Figure 1. Platform overview — NIRMAAN application capture, 4 December 2026.*

## 02 Problem statement

Finding an event is only the beginning. Students must interpret requirements, identify skill gaps, find collaborators, investigate prior work and manage deadlines, often across disconnected tools. Popularity or recency does not necessarily indicate personal relevance. Teams assembled through existing friendships may lack critical capabilities, and superficial keyword searches may miss reworded ideas.

## 03 Our solution

| Challenge | NIRMAAN approach | Student outcome |
|---|---|---|
| Fragmented discovery | Searchable catalog and saved opportunities | A central workspace |
| Unclear relevance | Eight-signal fit ranking and confidence | Understand the recommendation |
| Missing capabilities | Why-not analysis and skill-gap insights | Identify actionable improvements |
| Unbalanced teams | Consent-based marginal skill coverage | Find complementary collaborators |
| Late idea overlap | Semantic retrieval and human review | Investigate prior work earlier |
| Scattered applications | Status board, reminders and timeline | Track progress |
| Privacy concerns | RLS, opt-in visibility and bounded AI context | Control exposure of personal data |

## 04 What makes NIRMAAN different

- **Explainability by design:** deterministic scores with reasons, concerns and counterfactual blockers instead of unexplained LLM rankings.
- **Cold-start support:** content-based signals work before behavioral history exists.
- **Coverage before headcount:** the team builder can stop when adding another member brings no value.
- **Evidence before judgment:** similarity is not proof of plagiarism; high-overlap cases receive human review.
- **Separated AI responsibilities:** optional generated explanations never overwrite measured results.
- **Database-enforced privacy:** access restrictions apply beyond frontend route guards.

## 05 Key features

| Module | Documented functionality | Status |
|---|---|---|
| Identity | Email registration, verification, password reset, five-step onboarding | Implemented in report |
| Google sign-in | Supabase OAuth when configured | Conditional; real callback not verified |
| Discovery | Server-side search, 14 filters, facets, pagination, sorting and URL state | Implemented in report |
| Fit intelligence | Matched/missing skills, score breakdown, confidence, why-not and next best action | Implemented in report |
| Saved and compare | Bookmarks, comparison of 2–4 listings, calendar export | Implemented in report |
| Team builder | Ranked candidates, coverage, balance, saved teams, invitations and responses | Implemented in report |
| Originality | Idea history, semantic matches, wording overlap and review routing | Implemented in report |
| Deep analysis | Gemini comparison and differentiation suggestions | Optional provider configuration |
| Assistant | Streaming Gemini or Claude responses using own-data context | Optional provider configuration |
| Profile | Editable skills, interests, preferences, visibility and resume extraction | Implemented in report |
| Dashboard | Next action, recommendations, deadlines, counts and skill gaps | Implemented in report |
| Applications | Ten statuses, notes, reminders and database-written timeline | Implemented in report; not automatic external submission |
| Alerts | Saved searches, notifications and preferences | Implemented in report |
| Review | Evidence queue and append-only decisions | Implemented in report |
| Administration | Role management, audit and ingestion monitoring | Implemented in report |
| Ingestion | Opt-in normalization, deduplication and verification framework | Live feed not verified |
| Plans | Free plan and forthcoming paid plans | UI only; no billing |

### Student dashboard

Personalized next action, skill gaps, recommended opportunities and workspace counts.

![Student dashboard](docs/screenshots/student-dashboard.png)

*Figure 2. Student dashboard — NIRMAAN application capture, 4 December 2026.*

### User profile and skills

Confirmed skills, resume-derived suggestions awaiting confirmation, preferences and opt-in team visibility.

![User profile and skills](docs/screenshots/user-profile.png)

*Figure 9. User profile and skills — NIRMAAN application capture, 4 December 2026.*

### Application tracking

Empty-state view of the application pipeline, with a route to browse opportunities and begin tracking.

![Application tracking](docs/screenshots/application-tracker.png)

*Figure 10. Application tracking — NIRMAAN application capture, 4 December 2026.*

### Smart alerts

Empty-state view for creating alerts based on opportunity criteria and personal fit.

![Smart alerts](docs/screenshots/smart-alerts.png)

*Figure 11. Smart alerts — NIRMAAN application capture, 4 December 2026.*

### Activity and personalization

Timestamped profile and originality activity, with a notice explaining the five-action threshold for behavioral personalization.

![Activity and personalization](docs/screenshots/activity-history.png)

*Figure 12. Activity and personalization — NIRMAAN application capture, 4 December 2026.*

## 06 End-to-end workflow

```mermaid
flowchart LR
    A[Discover] --> B[Understand fit]
    B --> C[Build team]
    C --> D[Validate idea]
    D --> E[Apply and track]
    E --> F[Improve profile]
    F --> A
    D --> G[Human review when flagged]
    G --> D
```

1. Create an account and complete the profile; confirm inferred resume skills.
2. Explore opportunities and filter or sort by fit.
3. Inspect score components and blockers; save or compare suitable listings.
4. Choose required skills and team size, inspect suggested candidates and send invitations.
5. Submit an idea for similarity screening and optionally request deep analysis.
6. Track applications, reminders and decisions; update skills and preferences for subsequent discovery.

The loop is a product workflow, not a claim of automated submission or outcome-based model retraining.

## 07 🖥️ Application Screenshots

<a id="07-application-screenshots"></a>

The following gallery indexes the original team-supplied application captures. Each link jumps to the corresponding full-width figure and explanation, avoiding duplicate images. [Open the application](https://3-7-53-250.sslip.io/).

### Platform overview gallery

[Platform overview](#platform-overview) · [Student dashboard](#student-dashboard)

### User experience and profile

[User profile and skills](#user-profile-and-skills)

### Opportunity discovery and recommendations

[Opportunity discovery](#opportunity-discovery) · [Organizations directory](#organizations-directory)

### Team building

[Team builder configuration](#team-builder-configuration) · [Team coverage and balance](#team-coverage-and-balance)

### Originality verification and AI analysis

[Originality submission](#originality-submission) · [Originality results and AI analysis](#originality-results-and-ai-analysis)

### Application and workspace management

[Application tracking](#application-tracking) · [Smart alerts](#smart-alerts) · [Activity and personalization](#activity-and-personalization)

Authentication, detailed fit breakdown, chatbot conversations, pricing and reviewer/admin screens are documented elsewhere in this README but are not pictured in the supplied captures.

## 08 System architecture

```mermaid
flowchart TB
    U[Student / Reviewer / Admin] --> UI[React SPA]
    UI <-->|Sign-in and session| AUTH[Supabase Auth]
    UI -->|Bearer JWT| API[FastAPI routers and middleware]
    API --> S[Services and SQLAlchemy Core]
    S --> FIT[Fit and why-not engine]
    S --> TEAM[Skill coverage engine]
    S --> ORIG[MiniLM originality engine]
    S <-->|Authenticated transaction| DB[(Supabase PostgreSQL + RLS)]
    ORIG -->|Vector retrieval via services| DB
    S <-->|Optional bounded context| LLM[Gemini / Claude]
    SRC[Opt-in opportunity sources] --> ING[Ingestion pipeline]
    ING --> DB
```

The frontend handles interaction and server-state caching. FastAPI validates requests and orchestrates services. Pure engine functions calculate decisions; PostgreSQL stores authoritative records and enforces access. Optional provider calls are server-side and separate from core scoring.

```mermaid
sequenceDiagram
    participant C as React client
    participant A as Supabase Auth
    participant F as FastAPI
    participant D as PostgreSQL
    C->>A: Sign in
    A-->>C: Session JWT
    C->>F: API request with bearer token
    F->>F: Verify JWT and session
    F->>D: Resolve role and establish caller claims
    F->>D: Execute as authenticated under RLS
    D-->>F: Authorized records
    F->>F: Compute result or orchestrate service
    F-->>C: JSON response or stream
```

## 09 Opportunity recommender

The recommender uses eight weighted signals rather than an opaque prediction. Unknown inputs are excluded and confidence reflects available evidence.

| Signal | Weight | Computation |
|---|---:|---|
| Skill match | 0.30 | Required and preferred skill coverage (80:20) |
| Interest | 0.12 | Domain interest or overlapping tags |
| Domain alignment | 0.10 | TF-IDF skill profile cosine similarity |
| Experience | 0.12 | Student level versus listing difficulty |
| Participation | 0.06 | Individual/team preference |
| Format | 0.05 | Online/offline/hybrid and location fit |
| Deadline feasibility | 0.12 | Lead time adjusted for availability |
| Behavioral affinity | 0.13 | Category, domain and skill affinity after at least five actions |

```text
fit = 100 × sum(weight × known signal) / max(sum(known weights), 0.5)
```

When skills, interests and domain are all unknown, fit is capped at 40; expired listings are capped at 30. Confidence is high at known weight ≥ 0.8, medium at ≥ 0.5, and low otherwise. Why-not analysis recomputes fit after removing a blocker to quantify its impact. TF-IDF is one signal, not the entire recommendation model.

```mermaid
flowchart LR
    P[Profile and activity] --> N[Normalize known signals]
    O[Opportunity requirements] --> N
    N --> W[Weighted scoring]
    W --> C[Caps and confidence]
    C --> R[Ranked opportunities]
    C --> B[Counterfactual blockers]
```

### Opportunity discovery

Search, category and domain filters, fit scores and matched or missing skills. Listings marked Demo data are not verified live postings.

![Opportunity discovery](docs/screenshots/opportunity-discovery.png)

*Figure 3. Opportunity discovery — NIRMAAN application capture, 4 December 2026.*

### Organizations directory

Searchable organization cards with opportunity counts and categories derived from the catalog.

![Organizations directory](docs/screenshots/organizations.png)

*Figure 4. Organizations directory — NIRMAAN application capture, 4 December 2026.*

## 10 AI team builder

The builder starts with the requester and greedily selects opted-in candidates by marginal contribution. Required skills carry more weight than preferred skills. Compatibility considers known availability, experience and interest similarity; duplication reduces gain.

```text
gain = 1.0 × new required coverage
     + 0.3 × new preferred coverage
     + 0.1 × breadth + 0.1 × compatibility
     - 0.15 × duplication

balance = 0.40 × coverage + 0.25 × role diversity
        + 0.25 × complementarity + 0.10 × (1 - redundancy)
```

Coverage measures the fraction of required skills held by the team. Complementarity uses pairwise skill-set dissimilarity. Selection stops at the size limit or when no candidate adds value; uncovered skills remain visible. The heuristic is not a guarantee of a globally optimal team.

```mermaid
flowchart TD
    A[Required and preferred skills] --> B[Consent-gated candidate pool]
    B --> C[Start with requester]
    C --> D[Compute marginal gain]
    D --> E{Positive gain and room?}
    E -->|Yes| F[Add best candidate]
    F --> D
    E -->|No| G[Coverage and balance report]
    G --> H[Save team and invite]
```

### Team builder configuration

Select an opportunity or required skills and set the maximum team size.

![Team builder configuration](docs/screenshots/team-builder.png)

*Figure 5. Team builder configuration — NIRMAAN application capture, 4 December 2026.*

### Team coverage and balance

The example covers all four required skills with two members, displays a balance score of 83 and explains the suggested collaborator’s contribution.

![Team coverage and balance](docs/screenshots/team-balance.png)

*Figure 6. Team coverage and balance — NIRMAAN application capture, 4 December 2026.*

## 11 Originality checker

The checker encodes idea text with `all-MiniLM-L6-v2` into normalized 384-dimensional vectors. PostgreSQL with pgvector uses an HNSW cosine index to retrieve similar reference ideas. Longer text is searched in sentence-packed sections to account for the model's 256-token limit. Word trigram overlap supplements semantic evidence; peer submissions are visible only to authorized reviewers.

| Top similarity | Verdict | Action |
|---|---|---|
| ≥ 0.75 | Substantial semantic overlap | Human review |
| ≥ 0.45 and < 0.75 | Related prior work | Compare evidence |
| < 0.45 | No significant match in current corpus | Show screening result |
| Model unavailable | Check not performed | No invented score |

Wording overlap can elevate a related match to review. Similarity is a corpus-dependent screening measure, not proof of plagiarism, patent novelty or universal originality.

```mermaid
flowchart TD
    I[Idea title and description] --> V[Validate and normalize]
    V --> M[MiniLM embeddings]
    M --> Q[pgvector cosine retrieval]
    Q --> W[Semantic and wording evidence]
    W --> T[Threshold verdict]
    T --> S[Persist result and matches]
    T -->|Flagged| R[Human review]
    S --> G[Optional Gemini analysis]
    G --> H[Validated qualitative report]
```

### Originality submission

Submit an idea title, description, optional domain and structured details for semantic screening.

![Originality submission](docs/screenshots/originality-checker.png)

*Figure 7. Originality submission — NIRMAAN application capture, 4 December 2026.*

### Originality results and AI analysis

The example shows a pending human review, a measured similarity of 85%, a visible reference match of 28%, and separate Gemini qualitative analysis. The interface also indicates a private peer match; its details are not exposed. Similarity is not a plagiarism finding.

![Originality results and AI analysis](docs/screenshots/originality-results.png)

*Figure 8. Originality results and AI analysis — NIRMAAN application capture, 4 December 2026.*

## 12 Generative AI and assistant

**Deep analysis:** Gemini receives the owner's idea and up to five reference matches, produces structured comparisons, meaningful differences and differentiation suggestions. Pydantic validates the output; unknown match identifiers are discarded. Provider failure is retryable and never changes the measured verdict.

**Assistant:** Gemini or Claude streams answers about the student's own opportunities, skills, applications, ideas and teams. The context excludes emails, identifiers, resume text, application notes and other students' records. The report describes browser-only conversation history and no model tools or web access.

```mermaid
flowchart LR
    A[Chat request] --> B[Validate and rate limit]
    B --> C[Load own data under RLS]
    C --> D[Bound and redact context]
    D --> E[Configured LLM]
    E --> F[SSE stream to browser]
```

## 13 Technology stack

| Layer | Technologies | Responsibility |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4 | Responsive SPA |
| Client data | TanStack Query, React Router, Zod | Cache, navigation and validation |
| Backend | Python, FastAPI, Uvicorn, Pydantic v2 | REST and streaming endpoints |
| Persistence | SQLAlchemy Core, PostgreSQL 17, Supabase | Explicit SQL and durable state |
| AI/ML | TF-IDF, NumPy, Sentence-Transformers, MiniLM, pgvector | Ranking, matching and semantic search |
| Generative AI | Google Gemini, Anthropic Claude | Optional analysis and chat |
| Auth | Supabase Auth, PyJWT | Sessions and verification |
| Resume | pdfplumber, python-docx | In-memory extraction |
| Scheduling | pg_cron | Database scheduled jobs |
| QA | pytest, Vitest, Playwright, axe | Automated tests |
| Infrastructure | GitHub Actions, Docker, Vercel and Render configuration | CI and deployment targets |

## 14 Database architecture

The report records 35 public tables and 21 versioned migrations, with RLS enabled. PostgreSQL replaces the separate Neo4j and FAISS components proposed in the original synopsis. Unknown catalog values remain NULL.

| Domain | Tables |
|---|---|
| Identity | `profiles`, `skills`, `interests`, `profile_skills`, `profile_interests`, `skill_evidence`, `profile_items`, `skill_gap_insights` |
| Catalog | `opportunities`, `organizations`, `opportunity_skills`, `opportunity_sources`, `opportunity_source_links`, `opportunity_embeddings`, `ingestion_runs`, `recommendation_events` |
| Activity | `applications`, `application_events`, `saved_opportunities`, `saved_searches`, `saved_search_hits`, `user_events`, `activities`, `notifications`, `notification_preferences` |
| Teams | `teams`, `team_memberships`, `team_target_skills` |
| Ideas | `ideas`, `idea_embeddings`, `idea_matches`, `reviews`, `review_decisions` |
| System | `audit_log`, `oauth_connections` |

```mermaid
erDiagram
    PROFILES ||--o{ PROFILE_SKILLS : has
    SKILLS ||--o{ PROFILE_SKILLS : describes
    ORGANIZATIONS ||--o{ OPPORTUNITIES : publishes
    OPPORTUNITIES ||--o{ OPPORTUNITY_SKILLS : requires
    SKILLS ||--o{ OPPORTUNITY_SKILLS : identifies
    PROFILES ||--o{ APPLICATIONS : tracks
    OPPORTUNITIES ||--o{ APPLICATIONS : receives
    PROFILES ||--o{ TEAMS : owns
    TEAMS ||--o{ TEAM_MEMBERSHIPS : contains
    PROFILES ||--o{ TEAM_MEMBERSHIPS : joins
    PROFILES ||--o{ IDEAS : submits
    IDEAS ||--o{ IDEA_EMBEDDINGS : encodes
    IDEAS ||--o{ IDEA_MATCHES : retrieves
    IDEAS ||--o| REVIEWS : triggers
    REVIEWS ||--o{ REVIEW_DECISIONS : records
```

This is a conceptual relationship diagram, not an exhaustive DDL export. Migrations define the authoritative constraints, indexes, grants and policies. Full-text search uses a GIN-indexed search vector; semantic retrieval uses pgvector HNSW. Apply migrations in order and test both fresh installation and upgrade paths.

## 15 Security architecture

| Control | Documented implementation |
|---|---|
| Authentication | Supabase issues tokens; API verifies signature, issuer, audience, expiry and session |
| Authorization | Role derived from database, never trusted from client |
| RLS | API uses authenticated role and caller claims within request transaction |
| Privilege changes | Audited admin-only function; default student role |
| Team privacy | Explicit opt-in before candidate visibility |
| Idea privacy | Peer matches restricted to authorized reviewers |
| Uploads | Size, type, signature and archive safety checks; in-memory extraction |
| LLM boundaries | Bounded context, validated outputs, server-only keys |
| Abuse prevention | Per-user rate limits; separate AI limits |
| Browser security | CSP and security headers |
| Audit | Append-only review decisions and audit log |
| OAuth | Optional encrypted Google tokens; writes require confirmation |

| Role | Scope |
|---|---|
| Student | Own profile, discovery, teams, ideas, applications and alerts |
| Reviewer | Authorized flagged ideas and review decisions; cannot decide own ideas |
| Admin | Role management, audit and ingestion operations |

Frontend guards are convenience controls; API and database checks are the authority. These are documented controls, not a new penetration-test certification.

## 16 API reference

The report's Appendix B lists these representative endpoints. Consult the running FastAPI OpenAPI schema for exact request/response contracts.

| Method | Endpoint | Purpose / access |
|---|---|---|
| GET | `/api/auth/me` | Current identity and role |
| PUT | `/api/profile` | Update own profile |
| POST | `/api/profile/resume/extract` | Resume extraction |
| GET | `/api/opportunities` | Search and filter |
| GET | `/api/opportunities/recommendations` | Ranked suggestions |
| POST | `/api/opportunities/compare` | Compare listings |
| PUT | `/api/saved/{opportunity_id}` | Save opportunity |
| POST | `/api/applications` | Track application |
| POST | `/api/teams/suggest` | Suggest team |
| POST | `/api/teams/{team_id}/respond` | Invitee response |
| POST | `/api/originality/check` | Screen idea |
| POST | `/api/ideas/{idea_id}/ai-analysis` | Owner-only deep analysis |
| POST | `/api/chat` | Stream assistant response |
| POST | `/api/alerts` | Create smart alert |
| GET | `/api/dashboard` | Dashboard data |
| GET | `/api/reviewer/queue` | Reviewer queue |
| POST | `/api/reviewer/reviews/{review_id}/decision` | Reviewer decision |
| PUT | `/api/admin/users/{user_id}/role` | Admin role change |
| GET | `/health`, `/ready` | Public health probes |

```bash
curl http://localhost:8000/health
curl -H "Authorization: Bearer $ACCESS_TOKEN" \
  http://localhost:8000/api/auth/me
```

Authenticated endpoints require a valid bearer token. JSON is the default response format; chat uses SSE and calendar export uses ICS. Errors contain a code, safe message and request identifier. Never commit access tokens.

## 17 Repository structure

Documented paths from the supplied README (not a freshly generated remote tree):

```text
NIRMAAN/
├── backend/
│   ├── app/
│   ├── e2e/fake_gotrue.py
│   ├── eval/
│   ├── tests/
│   ├── .env.example
│   └── requirements-dev.txt
├── frontend/
│   ├── e2e/
│   ├── .env.example
│   └── playwright.csp.config.ts
├── supabase/
│   ├── migrations/
│   ├── local/reset.sh
│   └── tests/
│       ├── run.sh
│       └── upgrade_test.sh
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SECURITY.md
│   ├── DEPLOYMENT.md
│   ├── EVALUATION.md
│   ├── ORIGINALITY_AI.md
│   ├── FEATURE_MATRIX.md
│   ├── AUDIT.md
│   └── screenshots/        # accompanying documentation assets
└── README.md
```

To inspect the current tracked tree after cloning, run `git ls-files`. Dockerfiles, Compose, CI workflow and hosting configurations are documented in the report; their exact paths were not independently confirmed.

## 18 Quick start

Prerequisites: Python 3.13, Node.js 22, npm, PostgreSQL 17 with pgvector, Git and a Supabase Auth project for interactive sign-in. The following follows the supplied local-development instructions; it has not been executed in this revision.

```bash
git clone https://github.com/shauryasinghal/NIRMAAN.git
cd NIRMAAN
# macOS, if PostgreSQL and pgvector are not installed:
brew install postgresql@17 pgvector
# From repository root; uses a scratch database:
supabase/tests/run.sh
```

Backend (terminal 1):

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
# Optional CPU-only PyTorch installation:
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements-dev.txt
cp .env.example .env
../supabase/local/reset.sh nirmaan_dev
python -m app.devseed all
uvicorn app.main:app --reload
```

> [!WARNING]
> The reset script is intended for disposable local databases only. Review the database target before running it. Demo seed data is not a verified opportunity feed.

Frontend (terminal 2, from repository root):

```bash
cd frontend
npm ci
cp .env.example .env.local
# Configure Supabase Auth and API settings according to the example file.
npm run dev
```

Open `http://localhost:5173`; API documentation is at `http://localhost:8000/docs`. The local PostgreSQL stub does not provide real GoTrue sign-in. Use hosted Supabase Auth or a local Supabase stack (`supabase start`, with Docker) and ensure the API database/auth configuration corresponds to the intended environment. The E2E fake GoTrue service is test-only.

## 19 Environment configuration

Use the checked-in `.env.example` files as the authoritative variable inventory. The current examples could not be opened, so only names supplied in the existing documentation are listed here; additional settings must be checked against source.

| Variable | Scope | Purpose |
|---|---|---|
| `DATABASE_URL` | Backend | PostgreSQL connection string |
| `VITE_SUPABASE_URL` | Frontend | Supabase project endpoint |
| `VITE_SUPABASE_ANON_KEY` | Frontend | Public client key; RLS must protect data |

Backend configuration also covers Supabase token verification, allowed origins, optional Gemini/Claude credentials and provider selection. Exact variable names and defaults must be taken from the actual example file. Never place database passwords, service-role keys or LLM credentials in Vite variables or committed files.

## 20 Testing and CI/CD

Run each command from the indicated directory, in separate subshells where appropriate.

```bash
# Repository root
supabase/tests/run.sh
supabase/tests/upgrade_test.sh
(cd backend && ./venv/bin/python -m pytest tests)
(cd frontend && npm test)
(cd frontend && npx playwright test)
(cd frontend && npx playwright test -c playwright.csp.config.ts)
(cd frontend && npm run build)
```

| Layer | Coverage |
|---|---|
| Database | Role isolation, RLS, IDOR and migration upgrade |
| Backend | Engines, API, security and provider failure paths |
| Frontend | Unit and component behavior |
| E2E | Auth, discovery, teams, originality, tracking, review, accessibility and responsive layouts |
| Build/CSP | Production build under security headers |

Historical results from the final report (8–9 October 2026), **not a current run**:

| Suite | Recorded passing | Later documented suite count |
|---|---:|---:|
| Backend | 155 | 527 |
| Frontend unit | 85 | 163 |
| Database security | 49 | 49 |
| Playwright E2E | 221 | 222 |
| Production CSP | 1 | 1 |

The later counts describe suite inventory, not verified passing results. GitHub Actions CI is documented; current workflow jobs, build status and deployment automation were not inspected. Before release, run the suites, inspect CI and validate migration compatibility. No passing CI badge is asserted.

## 21 AI evaluation

The final report compares each engine with a simple baseline. These are historical academic evaluation results, not production metrics.

| Engine | Metric | Baseline | NIRMAAN |
|---|---|---:|---:|
| Recommender | Mean NDCG@10 | 0.080 (recency) | 0.908 |
| Recommender | Mean Precision@10 | 0.06 | 0.58 |
| Team builder | Required-skill coverage | 68.6% (random) | 97.1% |
| Originality | F1 | 0.857 (keyword) | 0.958 |
| Originality | Recall@1 on hard paraphrases | 25.0% | 83.3% |

Evaluation used 64 demonstration opportunities, five synthetic ranking personas, 24 synthetic candidates, 50 reference ideas and 60 labelled screening examples. Relevance labels depend on profile signals; thresholds were tuned on the same labelled set. The figures demonstrate internal consistency and do not establish generalization to real students.

```bash
(cd backend && ./venv/bin/python -m eval.originality_eval)
```

## 22 Deployment

**Team-provided demo:** [https://3-7-53-250.sslip.io/](https://3-7-53-250.sslip.io/)

The report describes Dockerfiles, Docker Compose, a Vercel frontend configuration, a Render API blueprint and GitHub Actions. Supabase is the data and authentication service. These are documented deployment targets, not confirmation that the supplied demo currently uses them.

```mermaid
flowchart LR
    B[Browser] --> F[Frontend hosting target: Vercel]
    B --> A[API hosting target: Render]
    B --> S[Supabase Auth]
    A --> D[(Supabase PostgreSQL)]
    A --> L[Optional AI providers]
```

For a release: configure server secrets and database connectivity, apply reviewed migrations, configure frontend API origin and auth redirect URLs, build the services using repository configuration, verify health/readiness, run sign-in and core workflow smoke tests, and check logs and RLS. The report last confirmed 21 hosted migrations on 1 October 2026. Current Docker builds, hosting topology, email delivery and Google OAuth round trip require verification.

## 23 Limitations and roadmap

| Area | Documented completed work | Planned / not verified |
|---|---|---|
| Catalog | Demo fixtures and ingestion framework | Approved live sources and freshness checks |
| Ranking | Explainable content-based scoring | Learned weights and collaborative signals |
| Teams | Coverage-based suggestions and invitations | Outcome feedback and working-style preferences |
| Originality | Semantic and wording screening | Larger corpus, independent test split and threshold calibration |
| AI | Optional deep analysis and streaming assistant | Quantitative response-quality evaluation, multilingual support |
| Platform | Responsive web application | Mobile app, idea generator and mentor |
| Billing | Plans page | Secure payment and subscription processing |
| Operations | CI and deployment configuration | Verified production hosting, load testing, shared rate limiter |

The project is an academic prototype. Similarity can be inflated by shared campus vocabulary, and no score can guarantee eligibility, selection or originality. Demo listings are labelled and must not be treated as live verified opportunities.

## 24 Team and acknowledgements

**Team Code Blooded · T-102 · GLA University**  
B.Tech Computer Science and Engineering (AI/ML)

| Member | Contributions recorded in final report |
|---|---|
| Shaurya Singhal (Team Lead) | Architecture, team builder, integration, ingestion and Gemini originality analysis |
| Tahaseen Khan | Recommender, evaluation, AI assistant and originality privacy/accuracy improvements |
| Vedika Agarwal | Originality embeddings, dashboard frontend, pricing/subscription UI and dependency security updates |

**Project mentor:** Miss Chhavi Bajpai. We acknowledge the Department of Computer Engineering and Applications, GLA University, and the open-source communities behind the platform's technologies.

## 25 License and documentation

No repository-wide license could be verified during this revision; no license grant is asserted. Consult the repository owner before redistribution.

Additional technical documentation (paths supplied by the existing README):

- [Architecture](docs/ARCHITECTURE.md) · [Security](docs/SECURITY.md) · [Deployment](docs/DEPLOYMENT.md)
- [Evaluation](docs/EVALUATION.md) · [Originality AI](docs/ORIGINALITY_AI.md) · [Feature matrix](docs/FEATURE_MATRIX.md) · [Audit](docs/AUDIT.md)

Technical references: [React](https://react.dev/), [FastAPI](https://fastapi.tiangolo.com/), [Supabase](https://supabase.com/docs), [pgvector](https://github.com/pgvector/pgvector), [Sentence-Transformers](https://www.sbert.net/), [MiniLM model](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2), [Gemini API](https://ai.google.dev/gemini-api/docs), [Anthropic](https://docs.claude.com/).

Documentation basis: NIRMAAN Final Project Report (November 2026), especially Chapters 3–6 and Appendix B, and the team-supplied existing README. The remote source and linked documentation paths require final verification against the current branch.

---

<div align="center">

**NIRMAAN — Build with clarity. Innovate with confidence.**

[Back to top](#nirmaan)

</div>
