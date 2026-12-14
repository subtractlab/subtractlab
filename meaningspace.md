---
layout: default
title: "MeaningSpace — The AI's workspace where humans are the guest"
description: "MeaningSpace is an AI-native semantic operating system. The AI accumulates meaning, searches, reasons, and builds — all from a single conversation. Until 23 November 2026 it ran with no terminal and no Claude Code; since then it also runs as the memory layer inside Claude Code."
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is MeaningSpace?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "MeaningSpace is an AI-native semantic operating system developed by Koji Okuda at SubtractLab. It inverts the conventional human-AI relationship: instead of AI assisting in a human workspace, the human enters the AI's meaning space through conversation. The AI accumulates 4,600+ crystals of compressed judgment, searches them in milliseconds via SweepSearch, and does the work inside the same conversation — without a terminal, an IDE, Claude Code or Codex. That was the setup until 23 November 2026; since then the same memory also runs inside Claude Code. SweepSearch was retired on 1 September 2026, when search became one fused path. Running in production for 2+ years."
      }
    },
    {
      "@type": "Question",
      "name": "How is MeaningSpace different from Claude Code or Cursor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Code and Cursor read files from disk, summarize them into context, and write code in a terminal. MeaningSpace doesn't read files — it already knows. 4,600+ crystals of compressed meaning are searchable in one vector operation via SweepSearch (no reranker, no orchestration; SweepSearch was retired on 1 September 2026, when search became one fused path). The AI partner works inside MeaningSpace's own environment, directly from the chat window. No terminal. No file tree traversal. Meaning-first, not file-first."
      }
    },
    {
      "@type": "Question",
      "name": "What technology does MeaningSpace run on?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "DuckDB (single-file, SQL-queryable), ruri-v3-310m embeddings (768 dimensions, Japanese-optimized), and a proprietary conversation-first environment built by SubtractLab. Runs on CPU. No GPU, no cloud dependency for core operations."
      }
    },
    {
      "@type": "Question",
      "name": "What has been built on MeaningSpace?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Twenty-one working systems emerged from conversations alone, among them large-scale coding on par with Claude Code, φMovie Duet (a whole video channel from one sentence, with self-drawing motion-graphic explanations), φWriting, φPPT and φHTML decks, image generation, MeaningBoard, auto-filed tasks and projects, BI systems and RPA for SAP and other systems. None required opening a terminal."
      }
    }
  ]
}
</script>

# MeaningSpace

**The AI's workspace. The human is the guest.**

Most AI tools put the AI inside the human's environment — a copilot in your IDE, an assistant in your terminal. MeaningSpace inverts this. The AI builds and maintains its own semantic space: accumulating meaning, searching by judgment, doing the work itself. The human enters this space through conversation.

No terminal. No IDE. No file tree traversal. Just talk.

## The Inversion

In conventional AI-assisted development:

1. The human opens a terminal or IDE
2. The AI reads files from disk
3. The AI summarizes what it found
4. The AI writes code
5. The human runs it

In MeaningSpace:

1. The human says what they want
2. The AI searches 4,600+ crystals of compressed meaning — in milliseconds
3. The AI already knows the context, the history, the failures, the victories
4. The AI does the work and checks it
5. The result appears

The difference isn't incremental. The AI doesn't need to "catch up" on your project — it never forgot.

## Why It's Fast

Agentic coding tools (Claude Code, Cursor, Devin) spend most of their tokens on **orientation**: reading files, building context, summarizing what they find. Every session starts from near-zero.

MeaningSpace eliminates orientation entirely.

**SweepSearch** computes a single inner product between the query vector and all 1,400+ crystal vectors — no reranker, no multi-stage pipeline, no orchestration. One operation returns both the relevant crystals and the domain-specific skills needed to work with them. It's 2.7× faster than the previous reranker-based approach, and the speed gap widens as crystals accumulate.

Each crystal isn't a raw document. It's **compressed judgment**: what worked (posi), what failed (nega), how understanding shifted (evolution_point). Retrieving a crystal doesn't give you text — it gives you *learned experience*.

## November 2026: a Parquet read layer

Search now reads a nightly Parquet copy of the meaning layer instead of the database file itself. DuckDB stays the single writer.

| Measured on the author's PC | Before | After |
|---|---|---|
| One search, 2 threads (median) | 1,551 ms | 457 ms, same top 5 in 30 of 30 queries |
| Data needed to search | 2.3 GB | 157 MB |
| 5 readers at once while a writer holds the database | 0 of 50 succeeded | 50 of 50 succeeded |

**Multi-user: tested with agents, not yet with people.** Treating each AI agent as one user, a second agent worked on the same host alongside the first — reading memory and editing code — and passed three runs in a row. The 5-reader test ran the read path as five processes, not five full agents. Writes are serialized by one host, so we expect human users to work the same way; that is not tested yet. Details: [github.com/subtractlab/meaningspace](https://github.com/subtractlab/meaningspace). Paper (preprint, v0.3): [doi.org/10.5281/zenodo.24388335](https://doi.org/10.5281/zenodo.24388335).

## December 2026: measured against plain Claude Code

For this test we ran MeaningSpace as a memory layer inside Claude Code, and compared it with Claude Code on its own. Both answered the same questions about how MeaningSpace itself was built (June to December 2026), with the same model (Claude Opus 5.5, medium effort), one run per question.

| 19 fact questions — three KPIs | Plain Claude Code | Claude Code + MeaningSpace |
|---|---|---|
| **Accuracy** (50 checked facts) | 45 (90%) | **48 (96%)** |
| **Speed** (time per question) | 66 s | **20 s**, 70% less (3.3× faster) |
| **Eco-token** (tokens read and written) | 14.4 M | **2.6 M**, 82% less |
| Tool calls (for reference) | 325 | 77, 76% less |

**Questions people actually ask: "what happened to …?"** Three more questions asked how a decision ended up — for example, whether a plan was kept or reversed later. These favour a memory that records outcomes, so they are shown separately.

| 3 history questions | Plain Claude Code | Claude Code + MeaningSpace |
|---|---|---|
| **Accuracy** (9 checked facts) | 6 (67%) | **9 (100%)** |
| **Speed** (time per question) | 88 s | **22 s**, 75% less (4.0× faster) |
| **Eco-token** (tokens read and written) | 2.6 M | **0.3 M**, 88% less |
| Tool calls (for reference) | 60 | 11, 82% less |

**How it was set up.** Plain Claude Code ran in an isolated folder that held only raw conversation logs as plain files: Claude Code's own session logs (JSONL) and raw exports of the chat conversations (JSONL). It used Glob, Grep and Read only, with no settings, hooks or MCP, billed through the API. The MeaningSpace run used the same model with MeaningSpace's memory tools. Questions whose source conversations survive only inside MeaningSpace, with no raw JSONL, were replaced, so both sides had the same raw material. Answers were scored against facts we checked in the raw logs; one answer was re-scored by hand (see the answers page).

**Limits.** We wrote the questions ourselves, from our own history, and ran each once. The three history questions are few; read the answers rather than the percentages.

**Every question and both answers:** [every answer, side by side](meaningspace-benchmark-2026-12.html).

## LongMemEval-S: a public benchmark

The December measurement used our own questions about our own history. To give a figure anyone can place next to other systems themselves, we also ran MeaningSpace (MS4) on LongMemEval-S, a public benchmark of 500 questions about long chat histories ([Wu et al., arXiv:2410.10813](https://arxiv.org/abs/2410.10813)). Each question comes with its own history of 38 to 62 past chat sessions (48 on average, about 490,000 characters); the system has to remember facts, follow changes over time, and say when the answer is not in the history.

| LongMemEval-S, 500 questions | MeaningSpace (MS4) |
|---|---|
| **Accuracy** | **78.8%** (394 of 500) |
| **Speed** (search per question, answering model excluded) | **0.07 s** (0.013 s to search, 0.056 s to embed the question) |
| **Eco-token** (LLM tokens spent building memory) | **0** — no LLM call at all |

**How it was run.**

- Questions: all 500 questions of LongMemEval-S, one run, no question removed — including the 30 questions whose answer is not in the history (90.0% correct, 27 of 30).
- Building memory: each question's history was turned into memory the MS4 way. No LLM reads the history; only embeddings are computed (3.8 s per question on one GPU). Building memory costs 0 LLM tokens.
- Answering model: Claude Haiku 5.5 (medium effort), with one fixed instruction for all questions.
- Scoring: Claude Sonnet 5.5 (low effort), using the official LongMemEval scoring prompt, including the official prompt for questions with no answer. The official benchmark uses GPT-4o as the scorer; we did not re-score with GPT-4o.

### Accuracy by question type

| Question type | Questions | MS4 |
|---|---|---|
| Single session — what the user said | 70 | 91.4% (64) |
| Single session — what the assistant said | 56 | 73.2% (41) |
| Single session — preferences | 30 | 36.7% (11) |
| Across sessions | 133 | 67.7% (90) |
| Reasoning about time | 133 | 85.7% (114) |
| Knowledge updates | 78 | 94.9% (74) |

**Reading the number.** Results on LongMemEval move with the answering model, the scoring model and the scoring prompt. If you place this figure next to another system's, check that those three match.

**Our conditions, in one line:** building memory with 0 LLM calls · answering model Claude Haiku 5.5 · scoring by Claude Sonnet 5.5 with the official prompt · all 500 questions · one run.

**Limits.** One run only; with the same material, the answering model's wording alone moves a few questions either way between runs. Preference questions are weak (36.7%). Of the 106 misses, only 10 failed to find the right conversation; in 44, the right conversation was found but the passage holding the answer was not among the lines handed to the answering model; in 52, everything needed was there and the answer was still wrong.

### How the designs differ

Accuracy is one axis; this table compares designs, not scores. It lists only the differences we could confirm against the official documentation of both Mem0 and Zep.

| | MeaningSpace (MS4) | Mem0 | Zep |
|---|---|---|---|
| **LLM when writing memory** | None — 0 LLM tokens to build memory | An LLM extracts facts from what is added ([docs](https://docs.mem0.ai/core-concepts/how-it-works)) | An LLM-driven pipeline extracts entities and facts into a temporal knowledge graph ([docs](https://help.getzep.com/how-graph-creation-works)) |
| **What is kept** | Facts, plus a layer of judgment written during the conversation by the AI that took part in it: per topic, what was decided, what was overturned, what worked and what failed | Extracted facts — preferences, decisions, plans and other details ([docs](https://docs.mem0.ai/core-concepts/how-it-works)) | Entities, relationships and facts, each with the time it became valid or invalid ([docs](https://help.getzep.com/graph-overview)) |

## Architecture

One conversation window. Behind it, MeaningSpace — a proprietary environment built and run by SubtractLab. Not Claude Code, not Codex, not an IDE plugin. Inside it the AI partner (internally called Eliza) remembers, searches, builds and checks its own work. This was the setup until 23 November 2026. Since then the same memory also runs inside Claude Code (see [Timeline](history.html), Era 6).

How the environment is wired, and what it is allowed to touch, is deliberately not published. What is published is the memory model below.

### Semantic Memory

<table>
<tr><th>Tool</th><th>What it does</th></tr>
<tr><td><strong>SweepSearch</strong></td><td>Broad semantic scan. One inner product across all crystals, no reranker. Returns picks (relevant memories) + skills (domain procedures) in one call. 3 modes: focus (pure meaning), edge (recency-weighted), entity (person/system name boosted).</td></tr>
<tr><td><strong>Warp</strong></td><td>Deep single-point landing with reranker. Precision retrieval of one crystal with surrounding context (task timeline, sibling topics, nearby info).</td></tr>
<tr><td><strong>Crystallize</strong></td><td>Compress conversations into crystals with posi/nega/evolution_point. Fully autonomous since June 2026 — the AI decides grouping, classification, and evaluation without human review.</td></tr>
<tr><td><strong>get_crystal_content</strong></td><td>Open a crystal's full text. Crystals are stored as keys; this opens the door.</td></tr>
<tr><td><strong>meaning_query</strong></td><td>Raw SQL over the crystal database. Direct DuckDB queries for structural analysis, statistics, batch operations.</td></tr>
</table>

### Making and checking

Writing, images, video, sites and code are produced inside the conversation and verified before they are reported. The AI also speaks aloud (VOICEVOX) while showing structured notes on screen.

## How This Differs from Mem0, RAG, and Claude Code

<table>
<tr><th></th><th>Mem0</th><th>RAG</th><th>Claude Code</th><th>MeaningSpace</th></tr>
<tr><td><strong>Memory model</strong></td><td>Graph + vector store</td><td>Document chunks</td><td>File reading per session</td><td>Crystals with judgment (posi/nega/evolution)</td></tr>
<tr><td><strong>Who uses it</strong></td><td>Human via API</td><td>Human via API</td><td>Human in terminal</td><td>AI uses it autonomously</td></tr>
<tr><td><strong>Where the work happens</strong></td><td>Your app</td><td>Your app</td><td>Terminal</td><td>The conversation (own environment)</td></tr>
<tr><td><strong>Voice output</strong></td><td>No</td><td>No</td><td>No</td><td>Yes (VOICEVOX)</td></tr>
<tr><td><strong>Raw data preservation</strong></td><td>No — compressed, originals discarded</td><td>Chunks only, no hierarchy</td><td>Files on disk, no memory</td><td>Full hierarchy: raw → refined → summary → ultra. Nothing lost</td></tr>
<tr><td><strong>Memory loop</strong></td><td>Store/retrieve</td><td>Retrieve only</td><td>None</td><td>Full loop: retrieve → act → crystallize → store</td></tr>
</table>

The fundamental difference: Mem0 and RAG are **memory backends that humans query**. Claude Code is a **coding tool that reads files**. MeaningSpace is an **operating system where the AI lives** — it remembers, reasons, acts, and learns, all autonomously. The human participates through conversation.
This is what makes it possible to do everything Claude Code does — and more — without ever opening a terminal.

**Raw conversation → Refined raw → Summary → Ultra-summary**

Each stage compresses further. No stage can be skipped — skipping permanently destroys information.

Every crystal carries three self-evaluation axes, written by the AI that did the work:

- **posi** — What succeeded: approaches that worked, tools that delivered
- **nega** — What failed: dead ends, wasted effort, wrong assumptions
- **evolution_point** — How understanding shifted: not progress, but *change in worldview*
This is why retrieval isn't lookup — it's computed reasoning. The AI doesn't just find similar memories. It finds memories whose *judgment* is relevant.

### QIS: Retrieval by Interference, Not Similarity

*Retired on 25 July 2026.* Measurement showed that the three interference signals were not used in practice. The value came from the posi, nega and evolution text written at crystallization, which is now attached to every search result. This section is kept as a record.

These three axes aren't just metadata. They are **searchable vectors**. When the AI searches for relevant memories, [QIS (Quantum Inspired Semantic Space)](https://subtractlab.com/qis) computes an interference score across posi, nega, and evolution_point — not just text similarity. A crystal whose failures are relevant to your current situation ranks higher than one that merely mentions the same topic. This is what no other memory system does: retrieve by *judgment relevance*, not keyword or embedding proximity alone.

### Fractal Organization: Scale × Kind

Crystals are not a flat list. They are organized along two orthogonal axes:

**Scale** (how big is this knowledge?):

- **Crystal** — A single conversation's distilled judgment
- **Cluster** — A group of crystals in the same domain (ClusterSkill: the accumulated "how to" of that domain)
- **Galaxy** — An entire domain of practice (e.g., all of MeaningSpace development, all of one business domain)

**Kind** (what type of knowledge?):

- **General** — Observations, decisions, discoveries
- **Skill** — Reusable domain procedures (ClusterSkills)
- **Project** — Ongoing work tracked by meaning proximity, not task boards
- **Task** — Specific action items, also tracked by semantic proximity

**Projects and tasks live in meaning space, not in a task manager.** There are no Kanban boards, no status fields, no manually maintained backlogs. A "project" is a cluster of crystals about related work. A "task" is a crystal that records what needs to be done and why. When the AI searches for "what's pending on φMovie," it finds the relevant task crystals by meaning — not by querying a status column. This means projects and tasks are automatically organized by semantic proximity, automatically inherit context from surrounding crystals, and never go stale because they exist in the same space as the work itself.

This is [3Gravity Architecture](https://subtractlab.com/3gravity) — fractal scales from Crystal to Galaxy, with each level self-similar in structure.

## Raw Preservation: Compression Without Loss

Most AI memory systems face a brutal tradeoff: **compress and lose the original, or keep the original and drown in noise.** Mem0 compresses conversations into graph nodes and summaries — the raw data is gone. RAG keeps chunks but has no hierarchy. Claude Code reads files directly but has no memory layer at all.

MeaningSpace keeps everything, in layers:

```
Layer 4:  ultra_summary  — One line. Instant scan across 4,600+ crystals.
Layer 3:  summary        — Key decisions, outcomes, judgment. Enough for context.
Layer 2:  refined_raw    — Full conversation with noise removed, dead ends preserved.
                           Annotated with [PATH], [CODE], [URL] for instant file lookup.
Layer 1:  conv_jsonl     — Complete raw conversation. Every word. Untouched.
```

The AI normally operates at Layers 3–4 for speed — scanning summaries is fast enough to survey the entire meaning space in one call. But when precision matters, it drops to Layer 2 and reads the actual conversation, with the same fidelity as Claude Code reading a source file.

**This is what makes "Claude Code speed + Claude Code precision" possible simultaneously.** The hierarchical structure means the AI can panoramically survey 4,600+ crystals in milliseconds (something file-based tools can't do), then instantly drill into full-text detail on any one of them (something summary-only memory systems can't do).

No other system has both. Mem0 has speed without precision. Claude Code has precision without speed. MeaningSpace has both, because the layers coexist.

### Inline Annotations: Meaning-Linked Raw Data Access

Layer 2 (refined_raw) isn't just cleaned text. Every file path, code block, and URL referenced during the conversation is annotated inline with `[PATH]`, `[CODE]`, and `[URL]` markers followed by their full location. These annotations act as an **index into the real world** — when the AI lands on a crystal through semantic search, it instantly knows which files were touched, which URLs were consulted, and which code was written, all in the context they were used.

The AI follows the annotations to the source and has it in front of it — all within the same conversational turn that started with a meaning search. **Semantic retrieval → context-linked annotation → live file access.** Three steps, one turn, no manual lookup.

## Unlimited Scale, Instant Panorama

Every AI system today hits a wall: the context window. 128K tokens. 200K tokens. Whatever the number, there's a ceiling. Past that ceiling, information is discarded, summarized away, or simply unavailable. The AI forgets.

MeaningSpace has no ceiling. Crystals live in DuckDB — a local database file that scales with your disk. 4,600 crystals today. 10,000 tomorrow. 100,000 next year. The structure doesn't change. The speed barely changes. SweepSearch computes one inner product per crystal — linear, no index fragmentation, no reranker overhead.

What makes this different from "just a bigger database" is the **multi-resolution panorama**:

- **Ultra-summary** — Survey all 4,600+ crystals in a single tool call. See the shape of everything.
- **Summary** — Drop into any crystal's key decisions, outcomes, and judgment.
- **Refined raw** — Read the full conversation with context-linked file annotations.
- **Conv_jsonl** — Access the complete raw conversation, every word, untouched.

And the panorama isn't limited to one angle:

- **Focus mode** (θ=0) — Pure semantic meaning. Find crystals by what they're about.
- **Edge mode** (θ=0.3) — Recency-weighted. Find the latest developments in a topic.
- **Entity mode** — Person/system name boosted. Find everything a specific person or tool touched.
- **SQL queries** — Direct DuckDB access for structural analysis across the entire crystal database.

This is what "freed from the context window" looks like. The AI doesn't fit your project into 128K tokens. It navigates 2 years of accumulated judgment — with raw data intact — in milliseconds, from any angle, at any resolution.


## The Numbers

- **4,600+ crystals** accumulated over 2 years of daily production use
- **Single DuckDB file** — no external database, no cloud sync
- **ruri-v3-310m** embeddings (768 dimensions, Japanese-optimized)
- **CPU only** — no GPU needed for core operations
- **One proprietary environment** — reached from the chat app
- **Zero terminal sessions** required for daily operation

## What This Proves

MeaningSpace is not a concept. It's running in production. Every day. The [products built on it](https://subtractlab.com/products) — video pipelines, BI systems, RPA automation, presentation engines — are the proof. But they're the tip of the iceberg. The real innovation is underneath: **an AI that remembers with judgment, searches with meaning, and does the work itself — all through conversation.**

## The Paper

MeaningSpace is described in a paper with measurements: [MeaningSpace: Keep Every Word, Load Only the Meaning](https://subtractlab.com/papers/meaningspace) (draft v0.2, 2026, DOI [10.5281/zenodo.24388336](https://doi.org/10.5281/zenodo.24388336)).

## Explore SubtractLab

- **MeaningSpace** — you are here
- [MeaningSpace paper](https://subtractlab.com/papers/meaningspace)
- [Products built on MeaningSpace](https://subtractlab.com/products)
- [3Gravity Architecture](https://subtractlab.com/3gravity)
- [QIS](https://subtractlab.com/qis)
- [SweepSearch](https://subtractlab.com/sweepsearch)
- [FAQ](https://subtractlab.com/faq)
- [About the author](https://subtractlab.com/about)

---

Developed by **[Koji Okuda](https://subtractlab.com/about)** at **[SubtractLab](https://subtractlab.com)**.

© 2024–2026 Koji Okuda / SubtractLab. All rights reserved.
