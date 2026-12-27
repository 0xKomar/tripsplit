# TripSplit — From Group Chat to Tickets

An agentic group-trip planner and booking engine that turns a single group-chat brief into priced travel packages, collects votes and per-person shares, and books trains, flights, stays, and activities — **only after every participant has paid their share**.

![TripSplit Mission Control — live browser checkout, supplier API log, stay prebooking, and issued tickets](docs/screenshot-mission-control.png)

---

## Concept

**The problem.** Group trips stall in chat threads: dozens of messages to pick dates and a destination, polls nobody closes, and one friend fronting the cost for everyone else — then chasing bank transfers for weeks and handling delays alone.

**The solution.** Give TripSplit one brief (*"weekend in Prague for 6 from Warsaw, cheap, good food"*). The system proposes three priced packages backed by live suppliers, runs group voting, splits the total to the grosz, enforces a backend payment gate so **nobody fronts the money**, and dispatches both API and browser-driving agents to book every leg — then monitors disruptions and re-splits any price difference automatically.

**Key differentiators:**
- **Hard backend payment invariant:** Nothing is purchased until every share is settled; dropouts and price movements re-split automatically.
- **Hybrid supplier execution:** Unified port over real suppliers (PKP Intercity rail, Duffel flights, LiteAPI stays) plus deterministic simulators (`SUPPLIERS=`).
- **Replayable browser agent:** Automates checkout flows where no API exists, asks for explicit human approval before payment, hands over cleanly at CAPTCHA/OTP instead of bypassing it, and replays recorded trajectories with zero planner LLM calls on repeat runs.
- **Post-purchase disruption care:** Detects delayed or changed legs, rebooks the group, and settles top-ups or refunds in a single re-split.

---

## Achieved Prototype

TripSplit is a working full-stack monorepo (**TanStack Start / React 19 / TypeScript** + **FastAPI / Python 3.12** + **MongoDB replica set** + **Redis**) with strict architectural boundaries and end-to-end demo flows:

- **Group trip lifecycle:** Trip creation, invite links (`/join/$inviteCode`), voice-assisted brief input, 3-package proposal generation, voting, per-person share calculation, wallet/payment confirmation, itinerary attraction voting, and automated booking orchestration.
- **Agent execution & Mission Control UI:** Real-time browser checkout pane, supplier API terminal log, stay prebook-to-book progression, issued ticket stack, and an interactive **Agent Run Graph** visualizing LLM vs. replayed vs. rule-based steps (`/dev/agent-graph`, `/dev/motion`).
- **Production-grade engineering baseline:** Hand-rolled Argon2id auth + server-side sessions + signed CSRF + Redis-backed rate limiting, multi-tenant repository scoping (`TenantScopedRepository`), OpenAPI-generated TypeScript client (`openapi-ts`), Biome 2, `mypy` strict, `import-linter` (6 layer contracts), `dependency-cruiser`, Vitest, pytest, and Playwright E2E tests.

<p align="center">
  <img src="docs/screenshot-agent-graph.png" alt="TripSplit Agent Run Graph showing live EC 131 Warszawa to Praha booking steps and LLM/Replay/Rules counters" width="620" />
</p>

### Repository Layout

```text
frontend/                  TanStack Start — SSR + SPA (:3000, /api -> :8000)
  src/routes/              Landing, /login, /register, /app, /t/$tripId, /dev/*
  src/features/            Feature modules (agent-graph, mission-control, bookings, proposals, itinerary, wallet, voice)
  src/lib/api/             Generated OpenAPI client + TanStack Query hooks
backend/                   FastAPI — layered architecture
  src/app/agent/           Browser-driving booking agent, flow replay, planner, runner
  src/app/suppliers/       Live and simulated supplier adapters (PKP, Duffel, LiteAPI)
  src/app/routes/          HTTP surface + cookies + error mapping
  src/app/services/        Domain workflows, booking gate, re-splitting, transactions
  src/app/repositories/    MongoDB / Beanie persistence + TenantScopedRepository
  src/app/core/            Config, pure domain logic, security, rate limiting
docs/                      Product plan (PLAN.md), demo script (DEMO.md), conventions
```

---

## Igor Komar's Contribution (Verifiable Git Evidence)

All contributions below are preserved in this repository's git history (author `komar`, GitHub `@0xKomar`):

| Commit | Date | Branch / Scope | Evidence & Impact |
|---|---|---|---|
| `02c22c7` | 2026-10-31 | `main` (PR #16) | **`fix(web): make the agent parts of the UI easier to read`** — Refined typography, tabular numeric alignment, and visual clarity across 18 frontend files (`agent-graph/model.ts`, `agent-graph/model.test.ts`, `pipeline-node.tsx`, `run-counters.tsx`, `mission-control/{browser-pane,graph-strip,stay-pane,terminal-pane,ticket-stack}.tsx`, `bookings`, `proposals`, `itinerary`, `quick-plan`, `trust`). Replaced raw vault keys with readable field labels in the Agent Run Graph and fixed counter tile wrapping. Verified by `agent-graph/model.test.ts` (**13/13 tests passing**). |
| `7d77e4e` | 2026-10-31 | `main` (PR #15) | **`chore: deslop UI copy, agent messages and the longest module docstrings`** — Tightened user-facing UI copy, live agent feed messages, and module docstrings across 48 files spanning both Python backend (`agent/flows.py`, `agent/runner.py`, `ai/catalog_research.py`, `services/*`, `suppliers/duffel.py`, `core/*`) and React frontend (`bookings`, `brand`, `contributions`, `itinerary`, `showcase`, `voice`, `wallet`) with zero regressions. |
| `3b4ec21` | 2026-10-31 | `fix/agent-without-openai-key` (PR #17) | **`fix(agent): run on flows and rules when OPENAI_API_KEY is missing`** — Enabled the booking agent planner (`backend/src/app/agent/planner.py` + unit tests in `backend/tests/agent/test_planner.py`) to degrade cleanly to recorded flows and deterministic rules when no OpenAI API key is configured, falling back to human handoff for unknown checkouts instead of crashing. |

---

## Run Locally

### Prerequisites

- **Node.js 24** (`.nvmrc`) + **pnpm 11** (via `corepack enable pnpm`)
- **Python 3.12** + [**uv**](https://docs.astral.sh/uv/)
- **Docker** (for local MongoDB replica set on `:27018` and Redis on `:6380`)

### 1. Environment & Infrastructure

```bash
cp .env.example .env            # Generate AUTH_SECRET with: openssl rand -hex 32
docker compose up -d            # Starts MongoDB replica set (:27018) and Redis (:6380)
```

### 2. Backend (FastAPI)

```bash
cd backend
uv sync
uv run uvicorn app.main:app --reload --port 8000
```

### 3. Frontend (TanStack Start)

```bash
# From the repository root
pnpm install
pnpm dev                        # App at http://localhost:3000
```

> **Quick UI-only preview (no Docker required):** Run `cd frontend && pnpm dev` (or `./node_modules/.bin/vite dev`) and open `/`, `/dev/agent-graph`, or `/dev/motion` to inspect the landing page, Agent Run Graph replay, and Mission Control showcase scenes.

### 4. Verification & Quality Gates

```bash
# TypeScript: Biome lint/format, tsc, dependency-cruiser, Vitest, Vite build
pnpm verify

# Python: Ruff, mypy strict, import-linter, pytest (with testcontainers)
cd backend && uv run ruff check src tests scripts \
  && uv run ruff format --check src tests scripts \
  && uv run mypy && uv run lint-imports && uv run pytest

# End-to-end Playwright suite (requires docker compose up)
pnpm --filter web test:e2e
```
