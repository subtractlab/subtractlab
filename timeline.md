# MeaningSpace / DP Multi-Agent — Prior-Art Timeline

**First published: 2026-07-16 (JST) · Updated 2026-12-15 · SubtractLab (one builder + AI)**

The confirmed date of each mechanism's design, implementation and proof. Source: crystals inside MeaningSpace (timestamped, structured development records). The git history of this repository serves as a third-party-verifiable timestamp. Illustrated version: [history.html](https://subtractlab.com/history.html)

## Era 1 — Talking with AI, automating work
| Date | Event |
|---|---|
| 2023-02 | First conversations with AI (ChatGPT) — The first conversation is dated 2023-02-07. The 1,567 ChatGPT conversations from this period were later imported into MeaningSpace and can still be retrieved. |
| 2024-09 | Work automation with Claude begins — Practical automation — RPA, BI, report processing. The operating know-how of working with an AI, which everything later builds on, starts accumulating here. |
| 2025-03 | **MeaningSpace concept — the direction flips** — Stop fitting the AI into the human's file structure; let the human enter the AI's meaning space instead. Development of a personal AI memory OS begins, with subtractive design (remove the noise and meaning crystallizes) as its first principle. |
| 2025-03-23 | A memory database the AI searches, instead of business software — Asked whether one large, structured memory database searched by AI could replace business software altogether. The earliest recorded form of the idea that memory, not applications, should be the core. |
| 2025-03-28 | Why publish: declare existence, prove priority — "The same idea will surface elsewhere sooner or later." Recorded as the reason to publish with dates rather than keep the work hidden. |
| 2025-04-08 | Conversation as data — a two-layer model — A conversation is distilled into a structural layer, and the full text is opened only when the structure is not enough. Conversation itself becomes the data, instead of being collected later for training. |
| 2025-04-14 | **Hybrid storage decided — keep the originals, add a structured layer** — Original material is kept as it is, and a structured extraction is stored alongside it. The originality lies in how the two are combined, not in any single technique. This is the shape MeaningSpace still has: raw logs as ground truth, meaning layered on top. |

## Era 2 — A semantic memory OS takes shape
| Date | Event |
|---|---|
| 2026-01-02 | **The current DuckDB crystal database goes live (first crystal)** — Day one of the schema that stores conversations as crystals. It grew to 1,983 crystals by 2026-07-16. |
| 2026-05-16 | Multi-agent organizational OS concept written down — The idea of running several AI agents as an organization on top of MeaningSpace is crystallized. |
| 2026-06-04 – 06-07 | QIS (Quantum Inspired Semantic Space): design to Phase 0+1 — Success and failure vectors (posi_vec / nega_vec) back-filled for every crystal; the foundation of interference scoring implemented. |
| 2026-06-05 – 06-07 | SubtractLab brand established, subtractlab.com launched — Published on GitHub Pages (deployed 06-07), registered in Search Console, sitemap submitted. |
| 2026-06-11 | QIS interference formula, Model 2 — A combined formula — proximity as the main axis, plus a bonus for excess success and a penalty for excess failure — validated on real data. |
| 2026-06-13 | Crystallization fully mechanized — manual raw input removed — The path for raw data copied from the screen was closed; everything now flows through a pipeline that starts from the conversation logs. |

## Era 3 — A commander, and self-improvement
| Date | Event |
|---|---|
| 2026-07-04 | Sub-agent practice v2 — Chain, Swarm and Loop — When to run work in sequence, in parallel or in verification loops, and an escalation ladder from light to stronger models, written down as operating rules. |
| 2026-07-05 – | Clara bridge — a file-queue bridge between two AIs — A two-way bridge with another AI (Clara), built on a file queue and CDP monitoring; designed and partly implemented. |
| 2026-07-08 | **Self-learning pipeline (SelfEval → EWMA → self_preferences)** — The self-evaluation of every conversation is accumulated with decay and worn automatically as behavioral norms at the next boot. The same day, SelfRepair was designed (a repair task is filed automatically when a weakness score drops to −3.0 or below), four structural defects in the commander were fixed and Loop was formalized. |
| 2026-07-11 | self_preferences v8; cost structure measured — The cost of the API-billed route and the web-subscription route were measured side by side, and the DP route was made the default. |

## Era 4 — DP multi-agent (orchestrating web Claude)
| Date | Event |
|---|---|
| 2026-07-13 | **DP multi-agent foundation — five CDP lanes** — One lane = one Chrome = one profile = one CDP port. Findings fixed by measurement: an account-wide concurrency limit, 2.5-second staggered starts, the order for stopping zombie responses (three generations stopped in 3.6 s), persona contamination from user settings blocked by a neutralizing header, a split where Python touches files and DP decides, and no delete permission. The same day, all eight steps of the AutoCrystallize DP route were demonstrated. |
| 2026-07-14 | **Made permanent — dp_lease, dp_journal, dp_swarm, COMMANDER_PLAYBOOK** — A global slot lock across processes (ticket files, stale recovery after 15 minutes), a structured run journal, no more decisions based on UI strings (moved to DOM attributes), a Haiku production preset (deterministic check → retry on the same model → escalate), and a decision table for the commander. dp_swarm.py benchmark 4/4 PASS, 9–15 s per item, ¥0 extra cost. |
| 2026-07-15 | **Active coding loop in real use** — The commander runs its own checks and sends fixes back to a DP chat lane in an evaluator-optimizer loop; DP implemented the F6 flow hook v2 (mechanical detection of answers that skip memory). dp_swarm completed, response cleaning made permanent. Even the system manual was written by DP. |
| 2026-07-16 | **This timeline and the full architecture published** — The whole structure — DP multi-agent, self-learning, self-repair, active coding — illustrated on [Architecture](architecture.html). |
| 2026-07-25 | QIS retired — Measurement showed that QIS's three interference signals were not used in practice; the value came from the posi, nega and evolution text written at crystallization. The name was dropped, and that text is now attached to every search result. |

## Era 5 — Addresses for meaning, and public records
| Date | Event |
|---|---|
| 2026-09-01 | SweepSearch retired — one search path — Lexical search (BM25) and vector search fused by rank into a single search; from a result you descend into the section and read it. |
| 2026-09 | Line-level addresses for every crystal section — Every section of a conversation crystal carries the address of the log lines it came from. The model does not recall addresses; it selects them from a closed candidate set. |
| 2026-09-21 | **A tool that lights up skills** — Skills (procedures) are returned — title and a query to read them, nothing more — only when their similarity to the task clears a 0.80 threshold. Bundling skills into search results stopped. |
| 2026-10-04 | **Progress map — a map of files and a change ledger with reasons** — The present state of files and code is kept as a map; every change adds a tag, a reason and a reverse patch to a ledger. The tag stays in the conversation log and is linked to the conversation section when you look. No git. |
| 2026-10-07 | **Designs published as repositories (1–2)** — [meaningspace](https://github.com/subtractlab/meaningspace) and [ai-native-groupware](https://github.com/subtractlab/ai-native-groupware) published as dated public records of the design. |
| 2026-10-24 | The skill catalog leaves the prompt — The 25-line skill catalog in the always-loaded profile was removed — after checking that each of the 25 skills lights up within the top 3 for its own task. |
| 2026-11-07 | **Designs published (3–4) and the site rebuilt** — [progress-map](https://github.com/subtractlab/progress-map) and [threshold-skills](https://github.com/subtractlab/threshold-skills) published. subtractlab.com rebuilt as readable HTML in a single washi-and-sumi design on a golden-ratio grid. |
| 2026-11-19 | **Search learns about time** — Search by meaning alone does not know which result is newest, so an older plan could be returned as the current one. Each result now carries the date and a one-line summary of its conversation, plus the newest conversation on the same topic, checked by a reranker. In a test, an agent with no memory answered 7 of 8 time-sensitive questions correctly with these materials, against 2 of 8 with the old results. |
| 2026-11-19 | **A Parquet read layer — many readers, one writer** — Search now reads a nightly Parquet copy of the meaning layer; DuckDB stays the single writer. One search went from 1,551 ms to 457 ms with the same top 5 in 30 of 30 queries, the data needed to search shrank from 2.3 GB to 157 MB, and 5 readers at once succeeded 50 of 50 times while a writer held the database (0 of 50 before). Details in [meaningspace](https://github.com/subtractlab/meaningspace). |
| 2026-11-20 | A second agent on the same host — Treating each AI agent as one user, a second agent read the memory and edited code on the same host as the first, and passed the same steps three times in a row. Multi-user with people is not tested yet. |
| 2026-11-20 | **Design records archived with DOIs** — The four design records were archived on Zenodo with DOIs under the author's ORCID iD (0009-0003-9251-8455), licensed CC BY 4.0: [meaningspace](https://doi.org/10.5281/zenodo.24388284), [ai-native-groupware](https://doi.org/10.5281/zenodo.24388287), [progress-map](https://doi.org/10.5281/zenodo.24388289), [threshold-skills](https://doi.org/10.5281/zenodo.24388291). |
| 2026-11-20 | **Paper preprint published** — "MeaningSpace: Keep Every Word, Load Only the Meaning" (v0.2, not peer reviewed) published on Zenodo: [10.5281/zenodo.24388335](https://doi.org/10.5281/zenodo.24388335). It reports the Parquet read layer, time-aware retrieval results and the first test with agents as users. |

## Era 6 — MeaningSpace as memory for Claude Code
| Date | Event |
|---|---|
| 2026-11-23 | **MeaningSpace moves onto Claude Code** — The AI partner now runs inside Claude Code, and MeaningSpace becomes its memory. Each turn, hooks bring in the relevant past, and memory is searched with MeaningSpace's tools instead of by reading files. In a first test on five questions about past decisions, Claude Code with MeaningSpace answered 89% correctly; plain Claude Code, searching files and folders, answered 59%. Time and tool calls fell by about 60%. |
| 2026-12-06 | **Measured against plain Claude Code — better on all three KPIs** — Questions about how MeaningSpace itself was built, same model, both run inside Claude Code. Plain Claude Code read only raw conversation logs (JSONL) as files. On 19 fact questions: accuracy 90% → 96%; speed 70% less (66 s to 20 s per question); eco-token: tokens 82% less. On 3 "what happened to …?" questions, accuracy 67% → 100%. This compares two setups on Claude Code; it is not a comparison with the earlier chat-based MeaningSpace. Every question and both answers: [every answer, side by side](meaningspace-benchmark-2026-12.html). |

## Lineage — MS1 to MS4
| Date | Event |
|---|---|
| 2025-10 | MS1 — a meaning space you could see in 3D — The first working form, running by 2025-10-19 at the latest: conversations kept in a SQLite database, each given coordinates in a meaning space and drawn as a 3D view in the browser. SQLite later proved too slow for the way the AI searched it. |
| 2026-01-02 | MS2 — the crystal database on DuckDB — The memory moved to DuckDB, and the first crystal was written on this day. Conversations were stored as crystals and searched by the AI instead of read as files. It grew to seventeen tables. |
| 2026-08-30 | **MS3 — same idea, rebuilt crystallization** — The third generation was named. The core concept of MeaningSpace was kept unchanged; what changed was the method of crystallization, and the database was reshaped to fit it, from seventeen tables to nine. After a conversation ends, an LLM reads it again, cuts it into topics and writes each topic's title, summary, outcome, successes and failures. |
| 2026-12-12 | **MS4 — the raw conversation becomes the ground** — MS4 began as MS3 plus one more layer: every line of the raw conversation, kept in full with line numbers and searchable. The aim was subtraction — find what MS3 was adding that could be removed, while keeping speed, accuracy and token use at least as good as MS3. |
| 2026-12-13 | The partner starts recalling through MS4 — The AI partner in Claude Code began recalling the past through MS4, with MS3 still running beside it. |
| 2026-12-14 | **MS4 stands on its own** — The move was completed: MS3 is no longer opened. Crystallization runs only in MS4, and no LLM reads the conversation again. See the Subtract update on the same day. |

## Era 7 — Subtraction: MS4
| Date | Event |
|---|---|
| 2026-12-14 | **Subtract update — the memory stops pushing, and stops paying to remember** — Two things were taken away on the same day. First, the hooks that brought the relevant past into every turn were removed; the partner now looks up its memory itself when the conversation needs it. Second, crystallization — the step that turns one conversation into memory — no longer uses an LLM. In MS3, an LLM read each finished conversation again: about 180 to 205 seconds and 0.43 to 1.28 million tokens per conversation. In MS4, the partner marks the conversation as it goes — the name of each topic, what was decided, what worked and what did not — and at crystallization a program only collects those marks: a median of 4.55 seconds and 0 tokens — about 40 times faster than the previous version, MS3. |
| 2026-12-15 | **Design: who and where, and many users** — Designed, not yet running. Every conversation carries one "who" and one "where". The gateway stamps the login identity onto it, whatever identity provider is used; without an identity there is no key, and the memory does not open — zero trust. Turns are cut at what the person says, and any stretch of a conversation is referred to by the conversation and its line numbers. Projects and tasks can change; the stretches of conversation they gather, once released, never change. |

---
*Every addition is dated by its commit. Evidence that entries were not altered: git history, GitHub Pages deploy records and search-engine index dates.*
