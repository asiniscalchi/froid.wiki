# Architecture

Froid is built using a modular architecture that separates external interfaces (Adapters), core business logic (Domain), and background processing (Workers).

## High-Level Overview

```mermaid
graph TD
    User([User]) <--> Telegram[Telegram Bot]

    subgraph Froid Application
        Adapter[Telegram Adapter] <--> Service[Journal Service]
        Service <--> DB[(SQLite + sqlite-vec)]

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
    Worker1 <--> LLM
    Worker2 <--> LLM
    Worker3 <--> LLM
    Worker4 <--> LLM
    Worker5 <--> LLM
    Worker6 <--> LLM
```

## Layers

### 1. Adapters (`src/adapters/`)
Adapters handle communication with the outside world. Currently, Froid supports a **Telegram Adapter** built with the `teloxide` framework. It translates Telegram messages into domain commands and formats domain responses back to the user.

### 2. Application (`src/app.rs`)
The application layer wires everything together. It initializes the database, runs migrations, configures services, and spawns background workers.

### 3. Journal Domain (`src/journal/`)
This is the heart of the system:
- **Repositories**: Handle data persistence (`JournalRepository`, `EmbeddingRepository`, `ExtractionRepository`, `DailyReviewRepository`, `DailyReviewSignalRepository`, `WeeklyReviewRepository`, etc.).
- **Services**: Coordinate complex operations like semantic search, AI generation, and state updates.
- **Backfill services**: Implement the reconciliation logic used by workers.
- **Entities**: Core types such as `JournalEntry`, `Extraction`, `DailyReview`, `DailyReviewSignal`, and `WeeklyReview`.

### 4. Workers (`src/workers/`)
Workers follow a **Reconciliation Loop** pattern. They periodically scan the database for work in a `missing` or `failed` state and call external APIs (LLM provider) to advance that state to `completed`. See [Workers](Workers) for details.

## Technology Stack

| Concern | Library |
|---|---|
| Language | [Rust](https://www.rust-lang.org/) (edition 2024) |
| Async runtime | [Tokio](https://tokio.rs/) |
| Database | [SQLite](https://www.sqlite.org/) via [sqlx](https://github.com/launchbadge/sqlx) |
| Vector search | [sqlite-vec](https://github.com/asg017/sqlite-vec) |
| Telegram | [teloxide](https://github.com/teloxide/teloxide) |
| LLM integration | [Rig](https://github.com/0xPlayground/rig) |
