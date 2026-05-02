# Information Model

This page explains how Froid treats and stores information — not just which tables hold what, but what the system *understands* about each journal entry and how that understanding is built up over time.

## The Two Layers

Every journal entry produces two independent representations:

| Layer | What it is | What it enables |
|---|---|---|
| **Embedding** | A 1536-dimensional vector encoding the semantic content of the text | Similarity-based search across all past entries |
| **Extraction** | A structured JSON document describing the emotional and psychological meaning of the entry | Pattern detection, richer daily reviews |
| **Daily Review Signal** | A granular theme, emotion, or behavior extracted from a daily review | Long-term trend analysis and tracking |

Both are computed asynchronously after the entry is stored. Neither is required for the core journaling flow — the raw text is always preserved and remains the authoritative record.

---

## Entry Extraction

When an entry is extracted, the LLM analyzes it and produces a structured document with six fields.

### `summary`
A short, neutral summary of what the note says. No interpretation, no advice.

### `domains`
A list of life areas mentioned or implied by the note — for example: `work`, `health`, `relationships`, `finance`. Open-ended: the model uses whatever labels fit the content.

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

Valence reflects whether the behavior appears helpful, harmful, or mixed — not whether it is inherently good or bad.

### `needs`
Psychological needs or values that the note touches on. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `label` | string | Name of the need (e.g. `autonomy`, `connection`, `recognition`) |
| `status` | enum | `activated`, `unmet`, `fulfilled`, or `unclear` |
| `confidence` | 0.0 – 1.0 | Model certainty |

`activated` means the need is salient without a clear signal of whether it is satisfied or not. `unmet` means it appears frustrated or blocked. `fulfilled` means it appears satisfied.

### `possible_patterns`
Cautious hypotheses about behavioral or emotional patterns suggested by the note. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `description` | string | Plain-language description of the pattern |
| `confidence` | 0.0 – 1.0 | Model certainty |

This field is capped at three items and is intentionally conservative. The prompt explicitly instructs the model not to claim a pattern is true based on a single note.

---

## Design Principles Behind the Extraction

The extraction prompt encodes several explicit constraints that shape what the system does and does not claim:

- **No advice.** The model describes what is present; it does not tell the user what to do.
- **No diagnosis.** No clinical language, no identity-level claims about the user as a person.
- **Absence is silence, not a claim.** If a note is short, ambiguous, or purely factual, the model returns empty arrays rather than forcing structure onto thin evidence.
- **Confidence is explicit.** Every detected element carries a confidence score. Low confidence is not an error — it is information.
- **One note is not a pattern.** `possible_patterns` exists to surface hypotheses, not conclusions. Patterns can only be validated across multiple entries over time.
- **Raw text is always the source of truth.** The extraction is an interpretation, not a fact. If the extraction and the original note conflict, the note wins.

---

## Semantic Search

In parallel with extraction, each journal entry is embedded as a 1536-dimensional float vector using OpenAI `text-embedding-3-small`. The same embedding process is applied independently to generated Daily Reviews. These vectors are stored in separate `sqlite-vec` virtual tables (`journal_entry_embedding_vec` and `daily_review_embedding_vec`).

When a user runs a semantic search query, the query text is embedded at runtime using the same model, and similarity is computed against the stored vectors. This allows retrieval by *meaning* rather than keyword matching — a search for "feeling overwhelmed at work" can surface past journal entries or daily reviews that capture that sentiment without using those exact words.

---

## Daily Review

Once per day, Froid generates a review of all entries from that day. The review synthesises both layers:

```
Raw entries  ──┐
               ├──▶  Review prompt  ──▶  Daily review text
Extractions  ──┘
```

The prompt instructs the model to:

1. Use the raw notes as the authoritative source.
2. Use the structured extractions as **analytical aids** — not as facts, but as signals that help notice repeated emotions, needs, and behaviors across multiple entries.
3. Summarise emotional and practical themes from that day only.
4. Identify notable patterns or tensions visible within that day.
5. Suggest one or two points of attention for tomorrow.

The key word is *today*. The daily review is deliberately scoped to a single day. It does not look back at previous days, does not reference historical patterns, and does not claim trends. The entry extraction layer is where per-note meaning is stored; the daily review is where it is synthesised into a reflection.

This design keeps the review grounded and avoids overstating what can be inferred from a limited window of evidence.

---

## Daily Review Signals

Signals are a secondary layer of extraction that operates on the output of the Daily Review. While the review is a human-readable text, signals are structured data points that enable long-term tracking and visualization.

A signal can be one of several types: `theme`, `emotion`, `behavior`, `need`, `tension`, `pattern`, or `tomorrow_attention`.

Each signal captures:
- **Label**: A concise name for the signal (e.g., "productive work", "anxiety").
- **Strength/Confidence**: Numerical scores (0.0 - 1.0) indicating how prominent the signal is and how sure the model is.
- **Valence/Status**: Contextual modifiers (e.g., `positive`/`negative` for behaviors, `unmet`/`fulfilled` for needs).
- **Evidence**: A quote or reference from the original text that supports the signal.

Signals are generated by a separate worker that takes the Daily Review text and the original journal entries (including their extractions) as context. This ensures that signals are grounded in both the synthesis and the raw data.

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
                                │    daily_review_embedding_vec    ← float[1536], enables semantic search over past reviews
                                │
                                └──▶ signals worker
                                          │
                                          ▼
                      daily_review_signals  ← granular tracking points (themes,
                                               emotions, behaviors, needs)
```
