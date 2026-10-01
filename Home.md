# AI-Powered SEC Filing Assistant

> Retrieval-augmented question answering over US SEC filings, where every answer cites the passage it came from — or states that the filings do not answer the question.

**Team 8** · BT4103 Business Analytics Capstone · NUS School of Computing · AY26/27 Semester 1
Sponsor: Prof Oh Hyelim · Final presentation **13 November 2026**

Setup and how to run the pipeline are in the [README](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#readme). The backlog is in [Milestones](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/milestones) and [Issues](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues), and the eighteen end-user stories behind them are in [User Stories](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/User-Stories).

*Page last reconciled against the code on 1 October 2026, at commit `d200540`.*

## The problem

The project is not solving "filings are long and hard to read".

> Retrieve the exact right passage, not merely a similar-looking one, from a corpus of near-identical financial text, and generate an answer that cites it verifiably.

The running example: *"How did this company's AI-related risk disclosure change between FY2023 and FY2024, and how does it differ from its closest peer?"* Trivial to state, tedious to answer by hand, and easy for current tools to answer plausibly but wrongly.

Two failure modes the design targets:

- **General-purpose LLMs** summarise fluently but not traceably. They can invent figures, or attach a real fact to the wrong company or year.
- **Keyword search** fails when the question's wording differs from the filing's, and cannot separate a peer's near-identical boilerplate from the passage that answers the question.

**FinRank** (Aug 2026) reports the best embedder reaching only **44.8% Recall@10** on financial evidence retrieval. Sub-billion encoders beat BM25 by at most 3.5 points, finance-adapted embeddings *underperformed* generic ones by 9.7 points, and hard negatives cost systems 13.0–20.5pp of pairwise accuracy.

**The scope makes the problem harder on purpose.** One industry (technology), fifteen peers, five years, so shared risk-factor boilerplate and prior-year language are abundant and hard negatives are natural rather than manufactured.

## Where the project stands

Layers 1–7 are built and reproducible from an empty `data/`, and only the app (L8) is still to come. A question runs end to end: parsed, searched once per filing it names, answered from the XBRL facts store if it asks for a reported figure the store holds, otherwise prompted and answered with `[n]` markers, then checked, with an abstention when the evidence is not there. M2 closed with all 36 of its issues done.

Merged since the last revision of this page, on 19 September:

- **Answers are checked.** Citation markers resolve to passages, and a sentence with an invented or missing marker is flagged ([#91](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/91)). Figures are checked against the cited passages and the facts store ([#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94)). The system abstains, with a reason, when nothing usable was retrieved or the model declines ([#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)).
- **Reported figures come from filed data.** A question asking for one is answered from the facts store and cites the table that prints it ([#100](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/100), [#103](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/103)).
- **Questions about several filings are split.** One naming two companies or two years is searched once per filing, so the passages cover every filing it asks about ([#102](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/102)).
- **Retrieval reaches further.** `FINAL_K` rose from 8 to 16 on measurement ([#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99)). Statement titles now sit in their table passages ([#95](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/95)), and BM25 searches the question without the company and year the filters already apply ([#92](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/92)). The cross-encoder reranker is built ([#93](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/93)), but nothing calls it yet: not the answer path, the evaluation harness or the app.
- **The evaluation tooling exists.** Retrieval metrics ([#97](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/97)), the generated XBRL benchmark ([#96](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/96)), the C0–C4 ablation runner ([#101](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/101)) and test coverage ([#105](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/105)).
- **Mistral answers as well as Ollama.** `LLM_PROVIDER` in `.env` chooses between them. Ollama is still the default, and Mistral's API answers in about 2 seconds with each member's own key ([#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107)).

| Measure | Current state |
|---|---|
| Filings | 75 · Form 10-K · fiscal years 2021–2025 |
| Companies | 15 US-listed tech firms, present in every fiscal year |
| Passages | 28,179 (17,564 prose, 10,615 table) |
| Passage size | median 1,186 characters, largest 2,090, smallest 84 |
| Passages over 2,048 characters | 0.07% |
| Carry a subsection heading | 71% |
| Benchmark questions in `benchmark/questions.jsonl` | **0 of 150** |
| Draft questions in the team's question bank | 48 (40 originals, 8 paraphrases) |
| Generated XBRL benchmark, `benchmark/generated.jsonl` | 12,579 questions on a full facts store; regenerated, not committed |
| Tests | 956, all passing; line and branch coverage of `src/` 73% when last measured, at `e7a9b3e` |

Passage counts by Item: 8 → 11,746 · 1A → 4,891 · 7 → 4,052 · 15 → 2,821 · 1 → 2,623 · 7A → 433 · 16 → 363 · 5 → 299.

**Company selection is a parsing decision, not a market-cap decision.** Six large caps were tried and dropped because their filings cannot be split into citable Items: Intel and IBM answer Items 7 and 8 by cross-reference to a separately filed document; Applied Materials' Item 8 truncates at 8,650 characters, losing the financial statements; Qualcomm's Item 1 runs to 200,000 characters in FY2024 because the Item 1A boundary is missed, so its risk factors land under the wrong citation. NVIDIA and AMD were dropped earlier for the same class of reason.

**The first end-to-end test points at retrieval.** On 18 September the 48 draft questions were run through the real pipeline against four open-weight models on Mistral's free API ([write-up](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/blob/main/docs/mistral-free-tier-evaluation.md)). The right company, year and Item were retrieved for 44 of 48, but the expected figure reached the prompt for only 12 of the 28 figure questions: the right section comes back, the table row holding the number does not. Both Ministral models stated all 12 of those figures correctly and mostly abstained on the rest. The retrieval fixes, [#85](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/85)–[#89](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/89), have all merged. Re-run on 23 September at `FINAL_K` 16, the figure reached the prompt for 22 of the 28, and both Ministral models stated all 22. Ministral 3 8B gave 20 of them to the exact digit, and Ministral 3 14B gave 17. These checks are automatic; hand grading is still to do.

The corpus is scoped by **fiscal year, not filing year**, so a cross-company question about FY2024 reaches the same year for all fifteen firms. Preprocessing was scheduled for weeks 6–9 and finished in week 4.

> **Verification figures are pending a re-run.** The EDGAR cross-check (50 of 50 filings matching on CIK, form, filing date, accession number and period of report), the table-row trace (32,934 of 32,934), the 94.4% verbatim prose figure and the XBRL spot-check (65 of 65) were all measured on the **10-company** corpus before the list grew to 15. Run `python -m src.pipeline verify` against the current corpus before any of these numbers is quoted in a presentation or report.

## Architecture

| Layer | Responsibility | Status |
|---|---|---|
| L1 Acquire | EDGAR client, rate-limited, resumable manifest | Done |
| L2 Parse | Segment into Items, rebuild tables as grids | Done |
| L3 Chunk | Section-aware passages: prose 1,800 characters, tables 720, both ≈450 tokens | Done |
| L4 Index | Chroma dense vectors + BM25 pickle + XBRL facts Parquet | Done |
| L5 Retrieve | Metadata filter → BM25 ∥ dense → RRF fuse → rerank | BM25, dense and hybrid done, each applying the metadata pre-filter and table boost ([#74](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/74)); the cross-encoder reranker is built ([#93](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/93)) but not yet called by the answer path or the harness |
| L6 Generate | Question parsing, routing, decomposition, grounded prompt, streamed generation held to an answer schema | Done: `query.py`, `numeric.py`, `decompose.py`, `prompt.py`, `generate.py`; answers on Ollama or Mistral's API ([#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107)) |
| L7 Verify | Citation resolution, numeric consistency, abstention | Done: citation resolution ([#91](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/91)), numeric and groundedness checks ([#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94)), abstention ([#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)) |
| L8 Serve | Streamlit app, the live demo deliverable | Not started: the Ask page ([#38](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/38)) is open. The only app code so far is `src/app/answers.py`, an HTML viewer for evaluation answers |

Query-time flow:

```
question
   ├─ understand : extract ticker, fiscal year, question type
   ├─ route      : a reported figure the store holds ─► XBRL facts store ─┐
   └─ retrieve   : once per filing named, filtered by metadata FIRST      │
                     ├─ BM25   top 50 ─┐                                  │
                     └─ dense  top 50 ─┴─ fuse (RRF) ─ top 16             │
                                             │                            │
                                   build grounded prompt                  │
                                             │                            │
                 Ollama or Mistral writes, citing sources as [1] [2]      │
                                             │                            │
                      resolve markers to chunk IDs, then verify ◄─────────┘
                                             │
                             answer with citations, or abstain
```

A figure question the facts store can answer never reaches a model: the answer is the filed value, citing the table passage that prints it. The reranker is built to sit between fusion and the cut to 16, but nothing calls it yet.

### The stack as built

Everything below is in `src/retrieval/constants.py`, `src/rag/constants.py` and `requirements.txt`, not aspiration.

| Component | Choice | Why |
|---|---|---|
| Dense index | **Chroma** 1.5.9, `data/index/chroma/`, cosine distance | Embedded, no server to run; filters applied inside the search via a `where` clause |
| Embedding model | **BAAI/bge-base-en-v1.5**, 768 dimensions, 512-token window | The 1,800-character chunk budget was calibrated to this window — about 450 tokens at four characters per token |
| Sparse index | **rank-bm25** 0.2.2, `data/index/bm25.pkl`, k1 = 1.5, b = 0.75 | Library defaults, left untuned on purpose: a baseline tuned harder than the alternatives is not a baseline |
| Facts store | **Parquet**, `data/index/facts.parquet` | One file, no database to install; numeric questions are a lookup, not a search |
| Fusion | Reciprocal rank fusion, k = 60, equal weights, figure questions included | Rank-based, so a BM25 score and a cosine similarity never have to be put on one scale. Equal is measured, not a default: lowering BM25's weight lost figures, 20 of 28 in the top 8 at equal weights against 13 with dense alone ([#95](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/95)) |
| Candidate depth | 50 per method, narrowed to 16 (`FINAL_K`) | Measured in [#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99): going from 8 to 16 gets 79% of what going to 20 gets, and at 20 the largest prompt plus the answer no longer fits Ollama's 8,192-token window |
| Generator | **Ollama**, `llama3.2:3b`, by default; **Mistral's API**, `ministral-8b-2512`, with `LLM_PROVIDER=mistral`; through LangChain's `ChatOllama` and `ChatMistralAI` | Ollama needs no account, key or network, so it is the fallback. Mistral answers in about 2 s, where a team laptop took about 4 minutes at `FINAL_K` 16 |
| Answer shape | Pydantic `GroundedAnswer`, sent to Ollama as the output format and to Mistral as a strict `json_schema` response format; prompt `grounded_v4` | The schema only admits the source numbers the prompt showed, so the model cannot cite a source it was not shown |
| Context window | 8,192 tokens on Ollama, set on every request; answers capped at 1,024 tokens | Ollama silently cuts an over-long prompt from the front. At `FINAL_K` 16 the largest prompt measured is 6,306 tokens, so it fits with the answer cap beside it (7,330) |
| Reranker (built, not yet called) | `cross-encoder/ms-marco-MiniLM-L-6-v2`, 22M params, CPU-viable; 0.3–0.9 s to rerank 50 candidates | The model most published rerank numbers are measured against, so ours are comparable; `bge-reranker-base` is the stronger fallback |

Vectors are normalised at encode time and scored by cosine, and a context header — company, ticker, fiscal year, form, Item, title — is prepended **at embed time only** and never stored. A table passage of bare figures embeds nowhere useful on its own; the header fixes that without letting our own annotation end up inside a citation.

Score thresholds (`MIN_BM25_SCORE` and friends) are all `None` deliberately. A threshold invented before the benchmark exists is a magic number with a confident name.

Three design commitments explain most of the code:

1. **Metadata filtering is load-bearing, not decoration.** Apple's FY2024 risk factors and its FY2023 risk factors are near-identical in embedding space. The filter is applied *before* scoring, and the retrievers search inside it.
2. **The model never writes a citation.** It only ever emits an integer marker. Markers are resolved back to chunk IDs afterwards and the citation is rendered from the passage's own stored metadata, so the model cannot invent a company, a year or a URL.
3. **Numeric questions route to structured data.** Reported figures come from the XBRL facts store, with the supporting table passage retrieved to cite them. This removes a whole class of hallucination.

## Evaluation

The project is a comparative study, so every technique has to be measurable in isolation.

- **Benchmark.** 150 hand-written Q&A pairs, 25 per member, each with a gold answer, gold chunk IDs, two hand-picked hard negatives (a peer's near-identical boilerplate and the same company's prior-year filing), difficulty and reasoning-type labels, plus an unanswerable subset to test abstention. 20% double-annotated for inter-annotator agreement. A second set is generated mechanically from the XBRL facts store and reported separately, because it measures whether exact figures are findable rather than whether hard questions are answerable.
  The record format is fixed and the loader is built (`src/evaluation/benchmark.py`, `benchmark/schema.md`); it rejects missing fields, duplicate question IDs and any chunk ID absent from the current corpus. It also takes comparison, change-over-time and unanswerable questions, which leave `ticker` or `fiscal_year` null or have no supporting chunks. **`benchmark/questions.jsonl` does not exist yet.** The 48 draft questions sit in the team's question bank, copied to `notebooks/test_data/test_questions.csv`; all are single-company, single-year and answerable, and none carries gold chunk IDs, so they cannot yet score retrieval.
  The generated set is built ([#96](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/96)). `python -m src.retrieval benchmark` writes 12,579 questions to `benchmark/generated.jsonl` from a full facts store, one for each current-year fact whose value appears in a passage of its filing. It is regenerated rather than committed, because re-chunking renames every chunk it points at.
- **Retrieval metrics.** Recall@k, nDCG@10, MRR, hard-negative accuracy. Built in `src/evaluation/metrics.py` ([#97](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/97)).
- **Answer metrics.** Faithfulness, citation precision and recall, correctness, abstention rate, latency, cost. So far the answer harness, `python -m src.evaluation`, reports abstention rates, overall and separately for answerable and unanswerable questions ([#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)), with each row's citation checks, latency and route. Faithfulness, correctness and cost are not scored yet. A busy provider is asked again before the run stops, and a stopped run still writes every answer before it ([#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107)).
- **Ablation matrix.** C0 naive BM25 → C1 section-aware chunks → C2 dense → C3 hybrid → C4 metadata filter → C5 reranking → C6 decomposition and verification. Row C0 has to be the unimproved system, or the gain from section-aware chunking is invisible. The runner for C0–C4 is built ([#101](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/101)), with C0 a fixed-window BM25 over whole filings rather than the section-aware index, but no run of it is committed yet. C5 needs the reranker added as a configuration. Decomposition and verification, for C6, are built.

Run traceability is by log file rather than by config directory: every download, parse and chunk run copies its terminal output to `logs/<command>-<timestamp>.log`, and `data/processed/` records the chunker settings that produced it, so a passage count on a slide traces to the run that produced it. Ablation runs are kept the same way. The runner writes each one to its own `results/<run-id>/`, with per-question results, summaries and the settings that reproduce it, and refuses to overwrite an existing run.

## Roadmap

| Milestone | Due | Scope |
|---|---|---|
| M0 — Pipeline Foundations | 10 Sep | L1–L3, delivered |
| M1 — Corpus Lock & Chunk Calibration | 18 Sep | Chunk size, overlap units, company count; requirement presentation — delivered |
| M2 — Retrieval Engine & Evaluation Harness | 25 Sep | L4–L6 behind one Retriever interface, rows C0–C4 — delivered |
| M3 — Grounded Answers & Streamlit App | 9 Oct | L7–L8; UI freezes on this date |
| M4 — Full Experiment Matrix & Code Freeze | 23 Oct | C0–C6, chunk-size sweep, regression tests, release tag |
| M5 — Demo Readiness & Handover | 6 Nov | Demo snapshot, smoke test, artefact archive |

Fortnightly from M2 onwards. The interim presentation on 16 October falls
between M3 and M4, so what is demoed there is the app M3 delivered the week
before rather than something built for the occasion. M5 lands a week before the
final presentation on 13 November, and that week is the buffer: building may run
past the interim, but nothing is scheduled to finish after 6 November.

The GitHub milestones carry the same dates. At this revision M2 is closed, with all 36 of its issues done. M3 has 8 open against 23 closed, eight days before it is due, and all 8 are the app's ([#36](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/36)–[#43](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/43)): L7 is done and L8 has not started. M4 has 9 open against 2 closed.

## Decisions

Settled in [#54](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/54), merged 9 Sep:

- **Chunk size is 1,800 characters.** At the previous 4,000, a 512-token embedder would have truncated about half of every passage at embed time with no warning. Passages over 2,048 characters are now 0.07%.
- **One unit, everywhere.** Budget and overlap are both characters — 1,800 and 300 — stated in `constants.py` and in the CLI help. No token-unit claim remains in the repo.

Settled since:

- **Corpus width: 15 firms.** Chosen by whether a filing parses into citable Items, not by market capitalisation. 75 filings, rectangular across fiscal years 2021–2025.
- **Index stack: Chroma + bge-base-en-v1.5 + rank-bm25 + Parquet.** This closes the discrepancy between the architecture blueprint (Qdrant + BGE-M3 + DuckDB) and the tentative architecture (Chroma + Parquet). The code went with the embedded options, and the blueprint has been corrected to match rather than the other way round.

- **Answers are held to a schema, and the model never writes a citation.** Settled in [#79](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/79), 16 Sep. A Pydantic schema is passed to the model as its output format, so a source number outside the prompt's sources cannot be decoded. Generation ran only on Ollama at first. Mistral was added beside it in #107, below.

- **Mistral answers beside Ollama, chosen with `LLM_PROVIDER`.** Decided in [#106](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/106) and built in [#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107), merged 1 Oct. Ollama stays the default, and it is what a demo falls back to if the key or the connection fails, since it needs no account, key or network. Each member answers with their own Mistral key.
  The case for a hosted model is speed. On a team laptop, `llama3.2:3b` took 2.3–3.4 minutes per answer at `FINAL_K` 8 and about 4 at 16, almost all of it reading the prompt. A 2 GB GPU is 4.4× *slower* than the CPU, because Ollama places only 3 of 29 layers on it ([#81](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/81)). Mistral's free API answers in a median of 2.2 s end to end.
  The default model is Ministral 3 8B, where the 18 September test recommended the 14B. At `FINAL_K` 16 the two stated the same 22 figures. The 8B gave more of them to the exact digit (20 against 17) and abstained less (2 against 4), and the free plan allows it 188 requests a minute against the 14B's 30.
  Three alternatives were tested and none did better. A local Qwen, the no-API-key option, read figures nearly as well but took a median of 25.8 s on an M2 Mac and invented a figure on 14 of the 16 questions the passages could not answer ([Local Qwen Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Local-Qwen-Test)). Google's Gemini free plan allows 20 requests a day per model and was mostly too busy to answer ([Gemini API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Gemini-API-Test)). On Groq's free plan, GPT-OSS 120B and Qwen 3.8 27B stated the same figures as Ministral 3 14B on the 59 answers that came back. But the quota could not finish the 48 questions, and Groq cannot stream an answer held to the schema ([Groq API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Groq-API-Test)).
- **`FINAL_K` is 16, and the fusion weights stay equal.** Both were measured rather than assumed, in [#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99) and [#95](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/95). The stack table above has the numbers.
- **Figures are checked after generation.** Every model rounded figures despite the prompt's rule to quote them exactly. Since [#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94), `verify_answer` checks each figure in an answer against the passages its sentence cites and, for a figure question, against the facts store. A rounded figure is accepted at the precision it shows. One that disagrees is flagged, and one the evidence cannot settle is marked unverified rather than passed.

Still open:

1. **Whose key the hosted app uses.** Each member's own key suits development. The app, once it is hosted, needs a key on the host, and whose Mistral account that comes from has not been decided.

## Team

Jarren Oh Ming Rui (lead) · Daryl Lim Jia Rong · Nicholas Low Jia Le · Poh Ting Yi · Tan An Qi · Wong Qian Qian Callista

Six workstreams: data engineering (L1), document intelligence (L2–L3), retrieval (L4–L5), generation (L6), reliability and evaluation (L7 and benchmark), product and delivery (L8 and PM). Benchmark writing is shared, 25 questions each.
