# Welcome to Froid Wiki

Froid is an AI-powered personal journaling system designed to help you capture, organize, and reflect on your thoughts through a simple Telegram interface.

## Key Features

- **Telegram Integration**: Capture journal entries naturally via a Telegram bot.
- **AI Extractions**: Automatically extract structured data (mood, topics, activities) from your entries using LLMs.
- **Semantic Search**: Find past entries based on meaning and context, not just keywords.
- **Daily Reviews**: Receive AI-generated summaries and reflections on your day.
- **Privacy First**: Local SQLite storage with `sqlite-vec` for vector embeddings.

## Documentation Sections

- [Architecture](Architecture) - High-level system design and components.
- [Data Model](Data-Model) - Database schema and relationships.
- [Processing Pipeline](Processing-Pipeline) - How entries flow through the system.
- [Workers](Workers) - Details on background reconciliation tasks.
