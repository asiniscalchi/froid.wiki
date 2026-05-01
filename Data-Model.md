# Data Model

Froid uses SQLite for structured data and `sqlite-vec` for vector embeddings.

## Entity Relationship Diagram

```mermaid
erDiagram
    journal_entries ||--o| journal_entry_extractions : "has"
    journal_entries ||--o| journal_entry_embedding_metadata : "has"
    journal_entry_embedding_metadata ||--|| journal_entry_embedding_vec : "contains"
    daily_reviews }o--|| journal_entries : "summarizes"

    journal_entries {
        int id PK
        string user_id
        string source
        string source_conversation_id
        string source_message_id
        text raw_text
        datetime received_at
        datetime created_at
    }

    journal_entry_extractions {
        int id PK
        int journal_entry_id FK
        text extraction_json
        string model
        string prompt_version
        string status
        string error_message
        datetime created_at
        datetime updated_at
    }

    journal_entry_embedding_metadata {
        int id PK
        int journal_entry_id FK
        string embedding_model
        int embedding_dim
        datetime created_at
    }

    daily_reviews {
        int id PK
        string user_id
        date review_date
        text review_text
        string model
        string status
        string error_message
        datetime created_at
        datetime updated_at
    }
```

## Key Components

### Journal Entries
The primary record of a user's input. Every message sent to the bot is stored here first.

### Extractions
Structured data extracted from entries. This allows for querying specific moods, activities, or topics without full-text or semantic search.

### Embeddings
Froid stores 1536-dimensional vectors (standard for OpenAI `text-embedding-3-small`) in a virtual table powered by `sqlite-vec`. This enables semantic similarity searches across all entries.

### Daily Reviews
Aggregated summaries generated once per day (or on-demand). They are linked to a user and a specific date.
