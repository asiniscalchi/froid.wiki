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
        end
        
        Worker1 <--> DB
        Worker2 <--> DB
        Worker3 <--> DB
        Worker3 -- Sends --> Telegram
    end
    
    subgraph External APIs
        LLM[OpenAI / LLM Provider]
    end
    
    Service <--> LLM
    Worker1 <--> LLM
    Worker2 <--> LLM
    Worker3 <--> LLM
```

## Layers

### 1. Adapters (`src/adapters/`)
Adapters handle communication with the outside world. Currently, Froid supports a **Telegram Adapter** built with the `teloxide` framework. It translates Telegram messages into domain commands and formats domain responses back to the user.

### 2. Application (`src/app.rs`)
The application layer is responsible for wiring everything together. It initializes the database, runs migrations, configures services, and spawns background workers.

### 3. Journal Domain (`src/journal/`)
This is the heart of the system. It contains:
- **Repositories**: Handle data persistence (`JournalRepository`, `JournalEntryExtractionRepository`, etc.).
- **Services**: Coordinate complex operations like semantic search, AI generation, and state updates.
- **Logic**: Defines the core entities like `JournalEntry`, `Extraction`, and `DailyReview`.

### 4. Workers (`src/workers/`)
Workers follow a **Reconciliation Loop** pattern. They periodically check the database for "pending" work (e.g., an entry without an embedding or an extraction) and perform the necessary external calls (e.g., to an LLM) to move the state to "completed".

## Technology Stack

- **Language**: [Rust](https://www.rust-lang.org/)
- **Runtime**: [Tokio](https://tokio.rs/)
- **Database**: [SQLite](https://www.sqlite.org/) with [sqlx](https://github.com/launchbadge/sqlx)
- **Vector Search**: [sqlite-vec](https://github.com/asg017/sqlite-vec)
- **Telegram Framework**: [teloxide](https://github.com/teloxide/teloxide)
- **LLM Integration**: [Rig](https://github.com/0xPlayground/rig)
