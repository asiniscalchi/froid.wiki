# Processing Pipeline

When a user sends a message to Froid, it passes through several stages before being fully processed.

## Flowchart

```mermaid
sequenceDiagram
    participant U as User
    participant T as Telegram Adapter
    participant S as Journal Service
    participant DB as SQLite
    participant W as Workers
    participant L as LLM (OpenAI)

    U->>T: Sends message
    T->>S: create_journal_entry()
    S->>DB: INSERT journal_entries
    S-->>T: Success
    T-->>U: "Entry captured!"

    Note over DB,W: Asynchronous reconciliation

    W->>DB: Find entries missing or with failed extraction
    DB-->>W: Entry IDs
    W->>L: Generate extraction
    L-->>W: Structured JSON
    W->>DB: INSERT / UPDATE journal_entry_extractions (completed)

    W->>DB: Find entries missing or with failed embedding
    DB-->>W: Entry IDs
    W->>L: Generate embedding
    L-->>W: float[1536] vector
    W->>DB: INSERT journal_entry_embedding_vec (completed)

    W->>DB: Find dates needing daily review
    W->>L: Generate daily review
    W->>DB: INSERT daily_reviews
    W-->>T: Send daily review

    W->>DB: Find daily reviews needing signals
    W->>L: Extract signals
    W->>DB: INSERT daily_review_signals

    W->>DB: Find weeks needing weekly review
    W->>L: Generate weekly review
    W->>DB: INSERT weekly_reviews
    W-->>T: Send weekly review
```

## Immediate vs. Asynchronous

**Immediate**: The entry is written to the database and the user receives a confirmation. This ensures low latency and guarantees the message is never lost, even if the LLM provider is temporarily unavailable.

**Asynchronous (reconciliation)**: Extractions and embeddings are handled by background workers on a polling interval. Workers target entries that are either missing a result record or have a previous `failed` record.

**Synthesis Pipeline**:
1. **Daily Reviews** are generated on a schedule from raw entries and extractions.
2. **Signals** are subsequently extracted from those daily reviews.
3. **Weekly Reviews** are generated at the end of the week, synthesising the daily reviews and signals into a high-level reflection.

Failed records are generally deleted or updated before a retry so the process is idempotent. If a worker cycle fails, the entry or review will be retried on the next interval.

See [Workers](Workers) for configuration and per-worker details.
