# Workers

Froid relies on background workers to handle long-running or external tasks. This keeps the user interface responsive and makes the system resilient to external API failures.

## Reconciliation Pattern

Each worker implements a **Reconciliation Loop**:
1. **Fetch**: Find items in the database that are in a "pending" or "incomplete" state.
2. **Execute**: Perform the necessary action (e.g., call OpenAI API).
3. **Commit**: Update the database with the result and move the state to "completed" (or "failed" with an error message).

## Active Workers

### 1. Embedding Reconciliation Worker
- **Task**: Generates vector embeddings for new journal entries.
- **Trigger**: New record in `journal_entries` without a corresponding entry in `journal_entry_embedding_metadata`.
- **Outcome**: Populates `journal_entry_embedding_vec` for semantic search.

### 2. Extraction Reconciliation Worker
- **Task**: Extracts structured metadata (mood, activities, entities) from entries.
- **Trigger**: New record in `journal_entries` with a `pending` extraction state.
- **Outcome**: Populates `extraction_json` in `journal_entry_extractions`.

### 3. Daily Review Delivery Worker
- **Task**: Generates a summary of the day's entries and delivers it to the user.
- **Trigger**: Scheduled time or date rollover.
- **Outcome**: A new `daily_reviews` record and a Telegram message sent to the user.

## Configuration
Workers can be enabled or disabled via CLI flags or environment variables (see `ServeConfig` in `src/cli.rs`).
