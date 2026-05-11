# Workers

Froid relies on background workers to handle long-running or external tasks. This keeps the user interface responsive and makes the system resilient to external API failures.

## Reconciliation Pattern

Each worker implements a **Reconciliation Loop**:

1. **Fetch**: Find entries in the database that are in a `missing` or `failed` state (up to a configurable batch size).
2. **Clean up**: Delete any pre-existing `failed` record for the entry before retrying, so the operation is idempotent.
3. **Execute**: Perform the external action (e.g., call the OpenAI API).
4. **Commit**: Write the result to the database and advance the state to `completed`, or record the error and mark it `failed`.

On the next interval, `failed` entries are eligible for retry. `pending` and `completed` entries are skipped.

## Active Workers

### 1. Embedding Reconciliation Worker (`src/workers/embedding.rs`)

- **Task**: Generates vector embeddings for journal entries.
- **Trigger**: Entries with no embedding record, or with a `failed` embedding record in `journal_entry_embedding_metadata`.
- **Outcome**: Populates `journal_entry_embedding_vec` and marks the metadata row `completed`. Enables semantic search.

### 2. Extraction Reconciliation Worker (`src/workers/extraction.rs`)

- **Task**: Extracts structured metadata (emotions, behaviors, needs, patterns) from entries.
- **Trigger**: Entries with no extraction record, or with a `failed` extraction record in `journal_entry_extractions`.
- **Outcome**: Populates `extraction_json` and marks the row `completed`.

### 3. Daily Review Delivery Worker (`src/workers/daily_review.rs`)

- **Task**: Generates a summary of the day's entries and delivers it to the user via Telegram.
- **Trigger**: Scheduled interval (configurable via `FROID_DAILY_REVIEW_DELIVERY_INTERVAL_SECONDS`).
- **Outcome**: A new `daily_reviews` record and a Telegram message sent to the user. Delivery status is tracked separately via `delivered_at` and `delivery_error`.

### 4. Daily Review Signal Reconciliation Worker (`src/workers/signals.rs`)

- **Task**: Extracts granular signals (themes, emotions, behaviors, etc.) from daily reviews.
- **Trigger**: Completed `daily_reviews` with no signal record or a `failed` signal status.
- **Outcome**: Populates `daily_review_signals` and marks the review `completed` in `signals_status`.

### 5. Daily Review Embedding Worker (`src/workers/embedding.rs` via generic worker)

- **Task**: Generates vector embeddings for completed daily reviews.
- **Trigger**: `daily_reviews` with a `completed` status but no embedding record, or with a `failed` embedding record in `daily_review_embedding_metadata`.
- **Outcome**: Populates `daily_review_embedding_vec` and marks the metadata row `completed`. Enables semantic search over past reviews.

### 6. Weekly Review Delivery Worker (`src/workers/weekly_review.rs`)

- **Task**: Generates a synthesis of the previous week's daily reviews and signals, then delivers it to the user via Telegram.
- **Trigger**: Scheduled interval (usually every Monday). It identifies the most recent completed ISO week and checks if a review already exists.
- **Outcome**: A new `weekly_reviews` record and a Telegram message sent to the user.

## Configuration

Workers are disabled by default. Enable and tune them via environment variables (or equivalent CLI flags):

| Variable | Default | Description |
|---|---|---|
| `FROID_EMBEDDING_WORKER_ENABLED` | `false` | Enable the journal entry embedding worker |
| `FROID_EMBEDDING_WORKER_BATCH_SIZE` | `20` | Entries processed per cycle |
| `FROID_EMBEDDING_WORKER_INTERVAL_SECONDS` | `300` | Polling interval |
| `FROID_DAILY_REVIEW_EMBEDDING_WORKER_ENABLED` | `false` | Enable the daily review embedding worker |
| `FROID_DAILY_REVIEW_EMBEDDING_WORKER_BATCH_SIZE` | `20` | Reviews processed per cycle |
| `FROID_DAILY_REVIEW_EMBEDDING_WORKER_INTERVAL_SECONDS` | `300` | Polling interval |
| `FROID_EXTRACTION_WORKER_ENABLED` | `false` | Enable the extraction worker |
| `FROID_EXTRACTION_WORKER_BATCH_SIZE` | `20` | Entries processed per cycle |
| `FROID_EXTRACTION_WORKER_INTERVAL_SECONDS` | `300` | Polling interval |
| `FROID_DAILY_REVIEW_DELIVERY_ENABLED` | `false` | Enable the daily review worker |
| `FROID_DAILY_REVIEW_DELIVERY_INTERVAL_SECONDS` | — | Polling interval |
| `FROID_WEEK_REVIEW_WORKER_ENABLED` | `false` | Enable the weekly review worker |
| `FROID_WEEK_REVIEW_WORKER_INTERVAL_SECONDS` | — | Polling interval |

All workers require `OPENAI_API_KEY` to be set.

## MCP Server Configuration

The MCP server runs alongside the workers in the same process when enabled.

| Variable | Default | Description |
|---|---|---|
| `FROID_MCP_ENABLED` | `false` | Enable the MCP Streamable HTTP server |
| `FROID_MCP_BIND` | `127.0.0.1:8080` | Bind address for the MCP server (use `0.0.0.0:8080` for Docker Compose) |

The MCP server requires `OPENAI_API_KEY` to be set (used by the semantic search tool to embed queries). See [Architecture — MCP Tools](Architecture#mcp-tools) for the full list of available tools.
