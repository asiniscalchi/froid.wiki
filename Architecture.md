# Architecture

Froid is built using a modular architecture that separates external interfaces (Adapters), core business logic (Domain), and background processing (Workers).

## High-Level Overview

```mermaid
graph TD
    User([User]) <--> Telegram[Telegram Bot]
    AIClient([AI Client / MCP Host]) --> MCP[MCP Server\nStreamable HTTP]

    subgraph Froid Application
        Adapter[Telegram Adapter] <--> Service[Journal Service]
        MCP --> Analyzer[Analyzer Tools]
        Analyzer <--> DB[(SQLite + sqlite-vec)]
        Service <--> DB

        subgraph Background Workers
            Worker1[Embedding Worker]
            Worker2[Extraction Worker]
            Worker3[Daily Review Worker]
            Worker4[Signal Worker]
            Worker5[Daily Review Embedding Worker]
            Worker6[Weekly Review Worker]
        end

        Worker1 <--> DB
        Worker2 <--> DB
        Worker3 <--> DB
        Worker4 <--> DB
        Worker5 <--> DB
        Worker6 <--> DB

        Worker3 -- Sends --> Telegram
        Worker6 -- Sends --> Telegram
    end

    subgraph External APIs
        LLM[OpenAI / LLM Provider]
    end

    Service -- Semantic search queries --> LLM
    Analyzer -- Semantic search queries --> LLM
    Worker1 <--> LLM
    Worker2 <--> LLM
    Worker3 <--> LLM
    Worker4 <--> LLM
    Worker5 <--> LLM
    Worker6 <--> LLM
```

## Layers

### 1. Adapters (`src/adapters/`)
Adapters handle communication with the outside world. Froid currently has two adapters:

- **Telegram Adapter** (`src/adapters/telegram/`): Built with `teloxide`. Translates Telegram messages into domain commands and formats domain responses back to the user.
- **MCP Adapter** (`src/adapters/mcp.rs`): Exposes the analyzer's read-only tools over the [Model Context Protocol](https://modelcontextprotocol.io/) Streamable HTTP transport. Enabled with `FROID_MCP_ENABLED=true`. See [MCP Tools](#mcp-tools) below.

### 2. Application (`src/app.rs`)
The application layer wires everything together. It initializes the database, runs migrations, configures services, and spawns background workers.

### 3. Journal Domain (`src/journal/`)
This is the heart of the system:
- **Repositories**: Handle data persistence (`JournalRepository`, `EmbeddingRepository`, `ExtractionRepository`, `DailyReviewRepository`, `DailyReviewSignalRepository`, `WeeklyReviewRepository`, etc.).
- **Services**: Coordinate complex operations like semantic search, AI generation, and state updates.
- **Backfill services**: Implement the reconciliation logic used by workers.
- **Entities**: Core types such as `JournalEntry`, `Extraction`, `DailyReview`, `DailyReviewSignal`, and `WeeklyReview`.

### 4. Analyzer (`src/journal/analyzer/`)
The read-only query layer. It exposes domain data through a set of typed tools consumed by the MCP adapter. Each tool maps to a service method on `JournalReadService`, `ReviewReadService`, or `SignalReadService`.

### 5. Workers (`src/workers/`)
Workers follow a **Reconciliation Loop** pattern. They periodically scan the database for work in a `missing` or `failed` state and call external APIs (LLM provider) to advance that state to `completed`. See [Workers](Workers) for details.

## MCP Tools

When `FROID_MCP_ENABLED=true`, the following read-only tools are available at `http://127.0.0.1:8080/mcp` (default bind):

| Tool | Description |
|---|---|
| `journal_get` | Retrieve a single journal entry by numeric id |
| `journal_get_recent` | Retrieve the N most recent journal entries |
| `journal_search_text` | Keyword search over raw entry text |
| `journal_search_semantic` | Semantic (vector) search over entry embeddings |
| `daily_review_get` | Retrieve the completed daily review for a specific date |
| `daily_review_get_range` | Retrieve completed daily reviews within a date range |
| `weekly_review_get` | Retrieve the completed weekly review for a given week start date |
| `weekly_review_get_range` | Retrieve completed weekly reviews within a date range |
| `signals_search` | Search daily review signals by type, label, or date range |

All tools are read-only. They never generate new reviews or modify data. Froid has no MCP authentication; restrict access at the network level. The default bind is `127.0.0.1:8080` (loopback only). Set `FROID_MCP_BIND=0.0.0.0:8080` when running in Docker Compose so other containers on the internal network can reach the server — do not publish the port to the host unless you add authentication.

## Technology Stack

| Concern | Library |
|---|---|
| Language | [Rust](https://www.rust-lang.org/) (edition 2024) |
| Async runtime | [Tokio](https://tokio.rs/) |
| Database | [SQLite](https://www.sqlite.org/) via [sqlx](https://github.com/launchbadge/sqlx) |
| Vector search | [sqlite-vec](https://github.com/asg017/sqlite-vec) |
| Telegram | [teloxide](https://github.com/teloxide/teloxide) |
| LLM integration | [Rig](https://github.com/0xPlayground/rig) |
