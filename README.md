# FinnacleDesk

An AI-powered Finance employee service desk for FinWorks, built with **FastAPI**, **Google Gemini**, **LangGraph**, **ChromaDB**, **SQLite**, and **FastMCP**.

Employees can ask Finance policy questions grounded in the company handbook, check their own expense claims, and upload receipt photos to file claims that are either automatically adjudicated in Python or routed to a manager with signed one-click approval/rejection links.

---

## Key Features

- **Handbook Q&A with Citations & Confidence (`handbook_search.py`, `build_index.py`, `handler.py`)**
  - Searches `handbook/finance-policy.md` indexed in ChromaDB (`chroma_data/`).
  - Restricts answers to retrieved rule IDs (e.g., `FIN-001`, `FIN-003`) and attaches source citations plus confidence (`verified`, `partial`, or `unsure`).
- **Privacy Guard & Scoped Claims Tool (`guard.py`, `finnacle_mcp_server/server.py`, `agent.py`)**
  - Blocks queries referencing another employee's staff ID (e.g., `E012`) before any AI call is made.
  - Runs an MCP server (`finnacle`) exposing `search_handbook` and `get_my_expense_claims` (which takes no employee input and reads the authenticated `asker_id` from request `_meta`).
  - Orchestrates tool calls via a LangGraph agent capped at `MAX_AI_CALLS = 4`.
- **Receipt Processing & Deterministic Claim Decisions (`receipt_reader.py`, `receipt_flow.py`, `claim_decision.py`, `claim_rules.py`)**
  - Reads PNG, JPEG, or WebP receipt images with Gemini, presents extracted details (`vendor`, `date`, `total`, `category`) for user confirmation or inline correction, and stores claims in SQLite (`data/claims.db`).
  - Evaluates claims deterministically in Python against `data/rule_card.csv` and `APP_NOW`:
    - `FIN-001`: meal limit by employee grade
    - `FIN-003`: claim submission deadline (`max_age_days`)
    - `FIN-008`: duplicate claim detection (normalized vendor + expense date)
    - `AUTO-001` guardrails: auto-approves only `meal` claims within `claim_total_max` that contain no prompt-injection / order-giving text (`ORDER_PHRASES` / `instructions_found`). Anything else goes to `manager_review`.
- **Manager Approval Workflow (`approvals.py`, `approval_pages.py`, `links.py`)**
  - Server-rendered HTML inbox at `/manager` listing claims in `manager_review` with failed rule checks and signed Approve/Reject links.
  - Links use HMAC-SHA256 signatures (key stored in `data/approval.key`), 48-hour UTC expiry, confirmation pages (`GET /approve?t=...`), and transactional "first click wins" recording (`POST /approve`).
- **Deterministic Test Suite & Replay Evals (`tests/`, `evals/`, `model_mode.py`)**
  - Unit and integration tests run offline without API keys.
  - End-to-end eval scenarios in `evals/scenarios.yaml` support `MODEL_MODE=live`, `record`, and `replay` (via saved responses in `evals/recordings/`), tracking task success, critical safety mistakes, hallucination rate, token usage, and latency.

---

## Architecture

> See also the interactive standalone diagram in [`docs/architecture.html`](docs/architecture.html).

```mermaid
flowchart TD
    subgraph Entry["1. Clients & HTTP Entry (127.0.0.1:8000)"]
        UI["Employee Chat UI (ui/index.html)"]
        API["FastAPI Server (main.py)"]
        CLI["CLI Tools (ask.py / check.py)"]
        APAGES["Approval Pages (approval_pages.py)"]
        MGR["Manager Browser / CLI (/manager, /approve)"]
    end

    subgraph Core["2. Desk Pipeline, Guard & Deterministic Rules"]
        GUARD["Privacy Guard (guard.py)"]
        HANDLER["Message Handler (handler.py)"]
        RFLOW["Receipt Flow (receipt_flow.py)"]
        DECIDE["Decision & Approval Engine (claim_decision.py, claim_rules.py, approvals.py, links.py)"]
    end

    subgraph AI["3. AI Orchestration, MCP & Gemini Gateway"]
        MCPR["MCP Runtime Bridge (mcp_runtime.py)"]
        AGENT["LangGraph Agent (agent.py, model_tools.py)"]
        MCPS["FastMCP Server (finnacle_mcp_server/server.py)"]
        ROCR["Receipt Reader OCR (receipt_reader.py)"]
        GEMINI["Gemini & MODEL_MODE (model_mode.py, gemini_client.py)"]
    end

    subgraph Data["4. Persistence, Index & Config"]
        SQLITE[("SQLite Claims Store (data/claims.db)")]
        CHROMA[("ChromaDB Index (chroma_data/)")]
        HB["Handbook & Indexer (finance-policy.md, build_index.py)"]
        CSV["Rule Card, Staff CSVs & APP_NOW"]
        KEY["HMAC Signing Key (data/approval.key)"]
    end

    subgraph Verify["5. Offline Tests & Evals CI"]
        TESTS["Unit & Integration Tests (tests/)"]
        EVALS["Eval Harness (evals/scenarios.yaml, test_evals.py)"]
        REC["Replay Recordings (evals/recordings/)"]
    end

    UI --> API --> HANDLER
    CLI --> HANDLER
    MGR --> APAGES --> DECIDE

    HANDLER --> GUARD
    HANDLER --> RFLOW --> DECIDE
    RFLOW -->|manager_review| DECIDE
    RFLOW --> ROCR --> GEMINI

    HANDLER --> MCPR --> AGENT <--> MCPS
    AGENT --> GEMINI
    MCPS --> CHROMA
    MCPS --> SQLITE
    HB --> CHROMA

    DECIDE --> SQLITE
    DECIDE --> CSV
    DECIDE --> KEY

    TESTS -.-> HANDLER
    EVALS --> REC
    GEMINI <--> REC
```

---

## Prerequisites

- **Python** `>= 3.12`
- **uv** package manager
- **Gemini API key** (for live AI / embedding calls)
- **LangSmith API key** (optional tracing; disable via `LANGSMITH_TRACING=false`)

---

## Setup

1. **Install dependencies:**
   ```bash
   uv sync
   ```

2. **Create `.env` from `.env.example`:**
   ```bash
   cp .env.example .env
   ```
   Configure the values in `.env`:
   ```env
   GEMINI_API_KEY=your_gemini_key_here
   LANGSMITH_API_KEY=your_langsmith_key_here
   LANGSMITH_TRACING=true
   LANGSMITH_PROJECT=finnacledesk
   APP_NOW=2026-12-09T14:45:00+05:30
   ```
   > **Note:** `APP_NOW` must be an ISO-8601 timestamp with a timezone offset. All expense deadline checks use `APP_NOW` instead of the system clock (`app_now.py`).

3. **Verify your setup:**
   ```bash
   uv run check.py
   ```

4. **Rebuild the handbook vector index (optional, if handbook changed):**
   ```bash
   uv run build_index.py
   ```

---

## Running the Application

### Web Server & UI

Start the FastAPI server:
```bash
uv run main.py
```

Once running, open:
- **Employee Chat Interface:** http://127.0.0.1:8000 (or http://localhost:8000)
- **Manager Approval Inbox:** http://127.0.0.1:8000/manager

#### Web Endpoints
- `GET /` — Serves the chat web UI (`ui/index.html`)
- `GET /api/employees` — Lists employees from `data/employees.csv`
- `POST /api/chat` — Processes a chat message and/or base64-encoded receipt image
- `GET /manager` — Manager approval inbox for `manager_review` claims
- `GET /approve?t=<token>` — Confirmation page for an approval/rejection link
- `POST /approve` — Records the manager decision once (`first click wins`)

### CLI Tools

- **Chat / attach a receipt from the terminal (`ask.py`):**
  ```bash
  uv run ask.py "What is my meal limit?" --as E012
  uv run ask.py --receipt receipts/RC-01.png --as E012
  uv run ask.py "Yes, file it" --as E012 --continue
  ```
- **List waiting claims or decide via approval link (`approvals.py`):**
  ```bash
  uv run approvals.py list
  uv run approvals.py decide "<approve_or_reject_link_or_token>"
  ```

---

## Running Tests & Evals

- **Run the unit & integration test suite (no API key needed):**
  ```bash
  uv run pytest
  ```

- **Run the evaluation suite in replay mode (deterministic, no API key needed):**
  - PowerShell:
    ```powershell
    $env:MODEL_MODE="replay"; uv run pytest evals
    ```
  - Bash / Zsh:
    ```bash
    MODEL_MODE=replay uv run pytest evals
    ```

- **Run evals against live Gemini or update recordings:**
  - `MODEL_MODE=live uv run pytest evals` (default when `MODEL_MODE` is unset)
  - `MODEL_MODE=record uv run pytest evals`

---

## Project Structure

```text
FinnacleDesk/
├── main.py                     # FastAPI server entry point & API routes
├── handler.py                  # Core message pipeline (guard, receipt flow, agent, citations)
├── agent.py                    # LangGraph agent calling Gemini + MCP tools
├── guard.py                    # Pre-AI staff ID privacy check
├── finnacle_mcp_server/        # FastMCP server (search_handbook, get_my_expense_claims)
├── mcp_runtime.py              # Per-request MCP client/session runner
├── handbook_search.py          # ChromaDB semantic search over the Finance handbook
├── build_index.py              # Builds/updates the ChromaDB index from the handbook
├── receipt_flow.py             # Receipt upload, confirmation, correction, and filing flow
├── receipt_reader.py           # Gemini receipt image extraction
├── claim_decision.py           # Rule card loading & AUTO-001 / prompt-injection guardrails
├── claim_rules.py              # Pure Python claim adjudication (FIN-001, FIN-003, FIN-008)
├── claims_store.py             # SQLite claims storage & seeding from data/expense_claims.csv
├── approvals.py                # Manager approval request & decision orchestration
├── approval_pages.py           # Server-rendered HTML routes (/manager, /approve)
├── links.py                    # HMAC-SHA256 token creation, verification & atomic DB update
├── app_now.py                  # Business date loader from APP_NOW
├── model_mode.py               # Gemini live / record / replay wrapper
├── model_tools.py              # Model & tool-calling helpers
├── gemini_client.py            # Gemini client configuration
├── ask.py                      # Terminal CLI for testing chat & receipt uploads
├── check.py                    # Environment & smoke-check verification script
├── data/
│   ├── employees.csv           # Staff roster & grades
│   ├── expense_claims.csv      # Seed expense claims
│   └── rule_card.csv           # Thresholds for FIN-001, FIN-003, and AUTO-001
├── handbook/
│   └── finance-policy.md       # FinWorks Finance Policy handbook
├── receipts/                   # Sample receipt images (PNG)
├── ui/                         # Static web chat frontend (index.html & assets)
├── tests/                      # Unit & integration tests (pytest)
└── evals/                      # Scenario-based eval runner, scenarios.yaml & recordings
```
