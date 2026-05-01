# Processing Pipeline

When a user sends a message to Froid, it passes through several stages before being fully "processed".

## Flowchart

```mermaid
sequenceDiagram
    participant U as User
    participant T as Telegram Adapter
    participant S as Journal Service
    participant DB as SQLite
    participant W as Workers
    participant L as LLM (OpenAI)

    U->>T: Sends Message
    T->>S: create_journal_entry()
    S->>DB: INSERT journal_entry
    S-->>T: Success
    T-->>U: "Entry captured!"

    Note over DB,W: Asynchronous Processing

    W->>DB: Poll for entries without extractions
    DB-->>W: Entry ID
    W->>L: Generate extraction (AI)
    L-->>W: JSON Metadata
    W->>DB: UPDATE journal_entry_extractions

    W->>DB: Poll for entries without embeddings
    DB-->>W: Entry ID
    W->>L: Generate embedding (AI)
    L-->>W: Vector [f32; 1536]
    W->>DB: INSERT journal_entry_embedding_vec
```

## Immediate vs. Asynchronous
- **Immediate**: The entry is stored in the database, and the user receives a confirmation. This ensures low latency and high reliability.
- **Asynchronous**: Extractions and embeddings are handled by background workers. If an LLM provider is down, the workers will retry until the work is completed.
