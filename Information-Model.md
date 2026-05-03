# Information Model

This page explains how Froid treats and stores information — not just which tables hold what, but what the system *understands* about each journal entry and how that understanding is built up over time.

## The Layers of Understanding

Froid builds understanding across three distinct time horizons:

| Horizon | Representation | What it enables |
|---|---|---|
| **Entry (Immediate)** | **Embedding** & **Extraction** | Semantic search and per-note structured meaning (emotions, behaviors, needs) |
| **Day (Daily)** | **Daily Review** & **Signals** | Daily reflection and granular tracking of themes/trends |
| **Week (Weekly)** | **Weekly Review** | High-level synthesis of progress, patterns, and long-term insights |

All representations are computed asynchronously. The raw text remains the authoritative record.

---

## Entry Extraction

When an entry is extracted, the LLM analyzes it and produces a structured document describing its emotional and psychological meaning (summary, domains, emotions, behaviors, needs, possible patterns).

*See [Entry Extraction Details](#entry-extraction) section for field-level documentation.*

---

## Semantic Search

Journal entries and daily reviews are embedded as 1536-dimensional vectors using OpenAI `text-embedding-3-small`. This allows retrieval by *meaning* rather than keyword matching.

---

## Daily Review

Once per day, Froid generates a review of all entries from that day. The review synthesises the raw entries and their structured extractions.

The daily review is deliberately scoped to a single day. It does not look back at previous days or claim long-term trends.

---

## Daily Review Signals

Signals are structured data points (themes, emotions, behaviors, needs, tensions, patterns) extracted from the Daily Review and its associated entries. They enable long-term tracking and visualization of trends that the daily review text describes.

---

## Weekly Review

Once a week (typically on Monday), Froid generates a **Weekly Review** covering the previous ISO week (Monday through Sunday).

The weekly review uses the following inputs:
- All **Daily Reviews** from that week.
- All **Daily Review Signals** from that week.

The prompt instructs the model to:
1. Synthesise the week's events and emotional arc.
2. Identify consistent themes, recurring behaviors, or persistent unmet needs.
3. Contrast different days (e.g., "the tension you felt on Tuesday seemed to resolve by Friday").
4. Provide a "Look Ahead" section with focus areas for the coming week.

Unlike the daily review, the weekly review is explicitly designed to identify **trends and progress**.

---

## Information Flow Summary

```
User message
     │
     ▼
journal_entries          ← raw text, permanent record
     │
     ├──▶ embedding worker
     │         │
     │         ▼
     │    journal_entry_embedding_vec    ← float[1536], enables semantic search
     │
     └──▶ extraction worker
               │
               ▼
          journal_entry_extractions      ← structured meaning (emotions, behaviors,
                                            needs, patterns), feeds daily review
                                │
                                ▼
                          daily_reviews  ← day-level synthesis, delivered via Telegram
                                │
                                ├──▶ embedding worker
                                │         │
                                │         ▼
                                │    daily_review_embedding_vec    ← float[1536]
                                │
                                ├──▶ signals worker
                                │         │
                                │         ▼
                                │    daily_review_signals  ← granular tracking points
                                │                │
                                └────────────────┤
                                                 ▼
                                           weekly_reviews  ← week-level synthesis,
                                                              delivered via Telegram
```
