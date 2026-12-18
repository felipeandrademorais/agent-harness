# Agent Harness

[![CI](https://github.com/felipeandrademorais/agent-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/felipeandrademorais/agent-harness/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1c3c3c.svg)](https://github.com/langchain-ai/langgraph)
[![MCP](https://img.shields.io/badge/Tools-MCP%201.29-6f42c1.svg)](https://modelcontextprotocol.io/)

A stateful, multi-agent AI runtime built on **LangGraph `StateGraph`** with configurable persona (**Soul**), pluggable capabilities (**Skills**), **Model Context Protocol (MCP)** tool integration, dynamic sub-agent spawning, and a human-in-the-loop **Sandbox** for shell safety. Messages arrive via **Telegram** (text and images) and conversation state is persisted in **PostgreSQL**.

---

## Architecture

### System Overview

```mermaid
flowchart TD
    User["User (Telegram: Text / Images)"] --> Channel["TelegramChannel (aiogram 3.x + Whitelist Middleware)"]
    Channel --> Dispatcher["Dispatcher (Timeouts & Boundary Error Recovery)"]
    Dispatcher --> Primary["PrimaryAgent"]
    Primary --> Graph["LangGraph StateGraph (MAX_GRAPH_STEPS = 15)"]

    subgraph Core["Agent Runtime"]
        Graph <--> LLM["LiteLLMChatModel (Ollama / OpenAI / Cloud LLMs)"]
        Graph --> Soul["Soul Loader (soul.md Persona & Rules)"]
        Graph --> Sandbox["Sandbox Permission Gate (Allowed / Confirm / Blocked)"]
        Sandbox -- "interrupt() HITL Approval" --> Channel
        Sandbox -- "Approved / Safe" --> Tools["ToolNode"]
        Tools --> Skills["SkillRegistry (shell, sql, ado, code_review, daily_report)"]
        Tools --> MCP["MCPManager (External MCP Servers)"]
        Tools --> Factory["AgentFactory (Scoped LangGraph Sub-Agents)"]
    end

    Primary <--> DB[("PostgreSQL 16 (asyncpg History & State Checkpointer)")]
```

### Human-in-the-Loop (HITL) Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Telegram)
    participant Channel as TelegramChannel
    participant Graph as LangGraph StateGraph
    participant LLM as LiteLLMChatModel
    participant Sandbox as Sandbox Gate
    participant Tools as ToolNode (Skills / MCP)
    participant DB as PostgreSQL

    User->>Channel: Send message (text or image)
    Channel->>Graph: Whitelist check + invoke thread_id
    Graph->>LLM: System prompt (Soul) + history + bound tools
    LLM-->>Graph: AIMessage (tool call or final answer)
    alt Tool call requires confirmation
        Graph->>Sandbox: Classify command risk
        Sandbox-->>User: LangGraph interrupt() confirmation prompt
        User-->>Sandbox: Approve or Reject
        alt Approved
            Sandbox->>Tools: Execute Skill / MCP tool
            Tools-->>Graph: ToolMessage result
        else Rejected
            Sandbox-->>Graph: Cancellation ToolMessage
        end
    else Safe tool call
        Graph->>Tools: Execute immediately
        Tools-->>Graph: ToolMessage result
    end
    Graph->>DB: Persist conversation turn
    Graph-->>User: Final formatted response
```

> For module-by-module design notes, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Architectural Decisions & Trade-offs

| Decision | Choice | Why & Trade-off |
|---|---|---|
| **Agent Loop** | LangGraph `StateGraph` with `interrupt()` | Native pause/resume state checkpoints for human confirmation instead of fragile custom `while` loops; caps execution at `MAX_GRAPH_STEPS = 15` to prevent runaway tool loops. |
| **LLM Abstraction** | `LiteLLMChatModel` wrapper over LiteLLM | Local-first support via Ollama with zero lock-in to a single provider; trades minor adapter overhead for swapping models via CLI config. |
| **Execution Safety** | 3-tier `Sandbox` (`allowed`, `requires_confirmation`, `blocked`) + Telegram user whitelist | Prevents destructive shell commands from running silently while keeping read-only inspection (`ls`, `git status`) frictionless. |
| **Extensibility** | Local Python `SkillRegistry` + `MCPManager` (`mcp==1.29.0`) | Built-in domain skills run in-process with low latency; external integrations connect over standard MCP without bloating core code. |
| **Persistence** | Async PostgreSQL (`asyncpg`) + `MemorySaver` in unit/integration tests | Keeps production state durable across restarts while allowing the full test suite to run hermetically with zero external services. |
| **Operations** | `typer` CLI (`ah`) + `systemd` (Linux) & `launchd` (macOS) installers | First-class setup (`ah init`), diagnostics (`ah doctor`), and daemon lifecycle management out of the box. |

---

## Demo & Usage Walkthrough

### 1. Guided Setup & Health Diagnostics

```bash
# Interactive configuration wizard (creates ~/.agent-harness/)
uv run ah init

# Verify config, database connectivity, LLM provider, and MCP servers
uv run ah doctor

# Inspect installed built-in and custom skills
uv run ah skills list
```

### 2. Example Telegram Session (with Sandbox Approval)

```text
User:   Check git status and remove the stale /tmp/build-cache folder.
Agent:  [Runs `git status` automatically — classified as Allowed]
Agent:  Confirmation required before running:
        `rm -rf /tmp/build-cache`
        Reply to approve or cancel.
User:   Approve
Agent:  [Resumes LangGraph checkpoint, executes command, persists turn]
        Working tree is clean and `/tmp/build-cache` has been removed.
```

### 3. Daemon & OS Service Lifecycle

```bash
uv run ah start                    # Foreground in dev, daemon in prod
uv run ah status                   # Check active process
uv run ah service install          # Install as systemd (Linux) or launchd (macOS) service
uv run ah stop                     # Graceful shutdown
```

---

## Prerequisites

- **Python 3.11+**
- **[uv](https://docs.astral.sh/uv/)** package manager
- **Docker** (for PostgreSQL 16 via `docker-compose.yml`)
- **[Ollama](https://ollama.ai)** running locally (or any LiteLLM-supported provider API key)
- **Telegram Bot Token** from [@BotFather](https://t.me/BotFather)

---

## Quick Start

```bash
# 1. Clone and install dependencies (including dev/test extras)
git clone https://github.com/felipeandrademorais/agent-harness.git
cd agent-harness
uv sync --all-extras

# 2. Start PostgreSQL (exposed on port 5455)
docker compose up -d db

# 3. Configure Telegram token, DB URL, and allowed user IDs
uv run ah init

# 4. Run diagnostics
uv run ah doctor

# 5. Start the agent
uv run ah start
```

---

## CLI Reference

| Group | Commands | Purpose |
|---|---|---|
| **Setup** | `ah init`, `ah doctor` | Interactive or flag-based setup and component health checks |
| **Lifecycle** | `ah start [--foreground\|--daemon]`, `ah stop`, `ah status` | Run and monitor the bot process |
| **OS Service** | `ah service install\|uninstall\|restart` | Manage Linux `systemd` or macOS `launchd` background service |
| **Config** | `ah config show [--raw\|-s SECTION]`, `ah config set K V`, `ah config edit [--soul\|--mcp]`, `ah config path` | Inspect and update `~/.agent-harness/` config (secrets redacted by default) |
| **Skills** | `ah skills list`, `ah skills add <path\|git-url>`, `ah skills remove <name>` | Manage built-in and user-installed skills |

---

## Built-in Skills & Sandbox Policy

### Built-in Skills

| Skill | Module | Capability |
|---|---|---|
| `shell` | `harness/skills/builtin/shell.py` | Execute shell commands gated by the `Sandbox` |
| `sql` | `harness/skills/builtin/sql.py` | Query databases via PostgreSQL MCP integration |
| `code_review` | `harness/skills/builtin/code_review.py` | Automated code review with GitLab MCP integration |
| `ado` | `harness/skills/builtin/ado.py` | Azure DevOps work item management |
| `daily_report` | `harness/skills/builtin/daily_report.py` | Summarize daily activity from ADO and Git |

### Sandbox Permission Tiers

| Tier | Behavior | Examples |
|---|---|---|
| **Allowed** | Executes immediately | `ls`, `cat`, `git status` |
| **Requires Confirmation** | Triggers LangGraph `interrupt()` and prompts user in Telegram | `rm -rf /tmp/test`, `docker stop` |
| **Blocked** | Always denied | `rm -rf /`, fork bombs |

Rules are configurable in `~/.agent-harness/soul.md` under `behaviors`.

---

## Project Structure

```text
agent-harness/
├── .github/workflows/ci.yml   # GitHub Actions CI running pytest on Python 3.11 & 3.12
├── ARCHITECTURE.md            # Detailed sequence diagrams & component notes
├── harness/
│   ├── agents/                # LangGraph StateGraph, PrimaryAgent, AgentFactory, tools adapter
│   ├── channels/              # Telegram channel (aiogram 3.x) + whitelist middleware
│   ├── cli/                   # Typer CLI (`ah`) + Linux/macOS service installers
│   ├── core/                  # Dispatcher, Sandbox permission engine, boundary exceptions
│   ├── memory/                # Async PostgreSQL repository & conversation history
│   ├── providers/             # LiteLLM chat model adapter & MCP client/manager
│   ├── skills/                # Skill registry & built-in skills
│   └── soul/                  # Persona & behavioral rules loader
├── config/                    # Default YAML configs (soul, skills, mcp)
├── tests/                     # 133 unit & integration tests across 11 modules
├── docker-compose.yml         # PostgreSQL 16 service
├── main.py                    # Application entrypoint
└── pyproject.toml             # Dependencies, pytest & ruff configuration
```

---

## Testing & Development

The test suite contains **133 tests across 11 modules** covering the LangGraph agent loop, HITL sandbox permissions, skill registry, MCP manager, LLM provider adapter, Telegram channel, PostgreSQL repository, CLI, and end-to-end integration flows. All tests run offline with mocked providers and an in-memory checkpointer.

```bash
# Install dev dependencies
uv sync --all-extras

# Run full test suite
uv run pytest -v

# Run a single module
uv run pytest tests/test_sandbox.py -v

# Lint with Ruff
uv run ruff check .
```
