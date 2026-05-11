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

When an entry is extracted, the LLM analyzes it and produces a structured document describing its emotional and psychological meaning.

### `summary`
A short, neutral summary of what the note says. No interpretation, no advice.

### `domains`
A list of life areas mentioned or implied by the note — for example: `work`, `health`, `relationships`, `finance`.

### `emotions`
A list of emotions detected in the note. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `label` | string | Name of the emotion (e.g. `frustration`, `relief`) |
| `intensity` | 0.0 – 1.0 | How strongly the emotion appears in the note |
| `confidence` | 0.0 – 1.0 | How certain the model is about this reading |

### `behaviors`
Actions, habits, or coping strategies described in or implied by the note. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `label` | string | Name of the behavior (e.g. `avoidance`, `exercise`) |
| `valence` | enum | `positive`, `negative`, `ambiguous`, `neutral`, or `unclear` |
| `confidence` | 0.0 – 1.0 | Model certainty |

### `needs`
Psychological needs or values that the note touches on. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `label` | string | Name of the need (e.g. `autonomy`, `connection`, `recognition`) |
| `status` | enum | `activated`, `unmet`, `fulfilled`, or `unclear` |
| `confidence` | 0.0 – 1.0 | Model certainty |

### `possible_patterns`
Cautious hypotheses about behavioral or emotional patterns suggested by the note. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `description` | string | Plain-language description of the pattern |
| `confidence` | 0.0 – 1.0 | Model certainty |

---

## Design Principles Behind the Extraction

The extraction prompt encodes several explicit constraints that shape what the system does and does not claim:

- **No advice.** The model describes what is present; it does not tell the user what to do.
- **No diagnosis.** No clinical language, no identity-level claims about the user as a person.
- **Absence is silence, not a claim.** If a note is short or ambiguous, the model returns empty arrays rather than forcing structure.
- **Confidence is explicit.** Every detected element carries a confidence score.
- **Raw text is always the source of truth.** The extraction is an interpretation, not a fact.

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

## Read Access (MCP)

All information layers are queryable by external AI clients through the MCP server. The available read tools map directly onto the data produced at each horizon:

| Horizon | MCP Tools |
|---|---|
| **Entry** | `journal_get`, `journal_get_recent`, `journal_search_text`, `journal_search_semantic` |
| **Day** | `daily_review_get`, `daily_review_get_range`, `signals_search` |
| **Week** | `weekly_review_get`, `weekly_review_get_range` |

Point-lookup tools (`journal_get`, `daily_review_get`, `weekly_review_get`) return `null` when no record exists for the requested id or date rather than erroring. Range and search tools return empty arrays. No tool generates new content — all reads are over already-completed records.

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
