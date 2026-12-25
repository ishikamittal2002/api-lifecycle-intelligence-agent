# API Lifecycle Intelligence & Cleanup Agent

An automated backend system that discovers Express/TypeScript API endpoints via Abstract Syntax Tree (AST) static analysis, tracks real-world traffic telemetry, investigates unused routes with a schema-validated AI cleanup agent, and enforces human-in-the-loop approval before deprecating or archiving endpoints.

---

## Architecture Overview

```text
┌────────────────────┐     ┌─────────────────────┐     ┌──────────────────────────┐
│  AST Route Scanner │────▶│  Neon PostgreSQL    │◀────│ Usage Telemetry Ingestor │
│  (TS Compiler API) │     │  (Prisma ORM)       │     │ & Inactivity Evaluator   │
└────────────────────┘     └──────────┬──────────┘     └──────────────────────────┘
                                      │
                                      ▼
                       ┌──────────────────────────────┐
                       │ AI Cleanup Investigation     │
                       │ Agent (Zod-Validated Output) │
                       └──────────────┬───────────────┘
                                      │ (Creates PENDING report)
                                      ▼
                       ┌──────────────────────────────┐
                       │ Human-in-the-Loop Governance │
                       │ (APPROVED / REJECTED Gate)   │
                       └──────────────────────────────┘
```

### Core Capabilities
- **AST-Based Route Discovery (`scannerService.ts`)**: Uses the official TypeScript Compiler API (`typescript`) to traverse Express route definitions (`app.get`, `router.post`, etc.) and extract HTTP method, path, file path, line number, and handler metadata without executing target code.
- **Traffic Telemetry & Inactivity Detection (`usageService.ts`)**: Ingests request counts, average latency, and last-called timestamps, automatically transitioning endpoints with zero traffic over a configurable threshold window from `ACTIVE` to `INACTIVE`.
- **Zod-Validated Investigation Agent (`aiAgentService.ts`)**: Extracts surrounding source code snippets, counts cross-file route references across the repository, and generates structured risk assessments (`LOW`, `MEDIUM`, `HIGH`), recommended actions (`SAFE_TO_REMOVE`, `DEPRECATE_FIRST`, `KEEP_ACTIVE`), and code patches using OpenAI (`gpt-4o-mini`) with a deterministic static/telemetry fallback when no API key is set.
- **Human-in-the-Loop Governance (`agentRoutes.ts`)**: Never mutates or deletes production routes automatically. Every investigation report starts in `PENDING` state and transitions an endpoint to `DEPRECATED` or `ARCHIVED` only after an explicit reviewer approval (`APPROVED`).

---

## Tech Stack

- **Runtime & Language**: Node.js, TypeScript (`tsc`, `tsx`)
- **Web Framework**: Express.js
- **Database & ORM**: PostgreSQL (Neon), Prisma ORM
- **Static Analysis & Validation**: TypeScript Compiler API, Zod
- **AI Integration**: OpenAI Chat Completions API (`gpt-4o-mini`) + deterministic static/telemetry fallback

---

## Project Structure

```text
api-lifecycle-agent/
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   └── schema.prisma          # Repository, Endpoint, UsageMetric, InvestigationReport
│   ├── src/
│   │   ├── config/
│   │   │   └── db.ts              # Prisma client instance
│   │   ├── routes/
│   │   │   ├── agentRoutes.ts     # AI investigation & human approval endpoints
│   │   │   ├── scanRoutes.ts      # Repository registration & AST scan triggers
│   │   │   └── usageRoutes.ts     # Traffic ingestion & inactivity evaluation
│   │   ├── services/
│   │   │   ├── aiAgentService.ts  # Code context extraction, Zod validation, review logic
│   │   │   ├── scannerService.ts  # TypeScript AST route extractor
│   │   │   └── usageService.ts    # Telemetry recording & status evaluator
│   │   ├── app.ts                 # Express app & route mounting
│   │   └── server.ts              # HTTP server entry point
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

---

## Local Setup

### Prerequisites
- Node.js 18+ and npm
- A PostgreSQL database (e.g., [Neon](https://neon.tech))

### 1. Clone and Install Dependencies
```bash
git clone [https://github.com/ishikamittal2002/api-lifecycle-agent.git](https://github.com/ishikamittal2002/api-lifecycle-agent.git)
cd api-lifecycle-agent/backend
npm install
```

### 2. Configure Environment Variables
Create a `.env` file inside `backend/`:
```env
PORT=4000
DATABASE_URL="postgresql://<user>:<password>@<host>/<dbname>?sslmode=require"
# Optional: enables LLM-powered investigation; falls back to deterministic static analysis if omitted
OPENAI_API_KEY=""
```

### 3. Run Database Migrations & Start Server
```bash
npx prisma migrate deploy
npm run dev
```
The API server starts at `http://localhost:4000`.

---

## API Reference

### Health Check
- **`GET /health`** — Verifies Express server and PostgreSQL database connectivity.

### Repository Scanning
- **`POST /api/scans`** — Registers a local repository path and runs the AST route scanner.
  ```json
  {
    "name": "my-express-service",
    "localPath": "/path/to/backend/src"
  }
  ```
- **`GET /api/repositories`** — Lists all scanned repositories and their discovered endpoints.

### Usage Telemetry & Inactivity Evaluation
- **`POST /api/usage/ingest`** — Records traffic metrics for an endpoint.
  ```json
  {
    "endpointId": "<endpoint-uuid>",
    "requestCount": 142,
    "lastCalledAt": "2026-11-23T15:00:00.000Z",
    "avgLatencyMs": 12.4
  }
  ```
- **`POST /api/repositories/:id/evaluate-status`** — Evaluates all endpoints in a repository against the inactivity window (default 30 days) and marks unused routes as `INACTIVE`.

### AI Investigation & Human Approval
- **`POST /api/endpoints/:id/investigate`** — Inspects source context and repo references for an endpoint and creates a `PENDING` investigation report.
- **`GET /api/reports?status=PENDING`** — Retrieves investigation reports (optionally filtered by `PENDING`, `APPROVED`, or `REJECTED`).
- **`PATCH /api/reports/:id/decision`** — Submits a human review decision and updates endpoint lifecycle status upon approval.
  ```json
  {
    "decision": "APPROVED",
    "reviewedBy": "ishika"
  }
  ```

---

## Roadmap
- [x] TypeScript Compiler API AST route scanner & Prisma persistence
- [x] Traffic telemetry ingestion & automated inactivity evaluator
- [x] Zod-validated AI cleanup investigation agent with human-in-the-loop approval
- [ ] React + TypeScript + Tailwind CSS governance dashboard
- [ ] Jest + Supertest automated integration test suite
