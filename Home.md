# AI-Powered SEC Filing Assistant

> Retrieval-augmented question answering over US SEC filings, where every answer cites the passage it came from — or states that the filings do not answer the question.

**Team 8** · BT4103 Business Analytics Capstone · NUS School of Computing · AY26/27 Semester 1
Sponsor: Prof Oh Hyelim · Final presentation **13 November 2026**

Setup and how to run the pipeline are in the [README](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#readme). The backlog is in [Milestones](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/milestones) and [Issues](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues), and the eighteen end-user stories behind them are in [User Stories](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/User-Stories).

## The problem

The project is not solving "filings are long and hard to read".

> Retrieve the exact right passage, not merely a similar-looking one, from a corpus of near-identical financial text, and generate an answer that cites it verifiably.

The running example: *"How did this company's AI-related risk disclosure change between FY2023 and FY2024, and how does it differ from its closest peer?"* Trivial to state, tedious to answer by hand, and easy for current tools to answer plausibly but wrongly.

Two failure modes the design targets:

- **General-purpose LLMs** summarise fluently but not traceably. They can invent figures, or attach a real fact to the wrong company or year.
- **Keyword search** fails when the question's wording differs from the filing's, and cannot separate a peer's near-identical boilerplate from the passage that answers the question.

**FinRank** (Aug 2026) reports the best embedder reaching only **44.8% Recall@10** on financial evidence retrieval. Sub-billion encoders beat BM25 by at most 3.5 points, finance-adapted embeddings *underperformed* generic ones by 9.7 points, and hard negatives cost systems 13.0–20.5pp of pairwise accuracy.

**The scope makes the problem harder on purpose.** One industry (technology), ten peers, five years, so shared risk-factor boilerplate and prior-year language are abundant and hard negatives are natural rather than manufactured.

## Where the project stands

Layers 1–3 are built, verified, and reproducible from an empty `data/`.

| Measure | Current state |
|---|---|
| Filings | 50 · Form 10-K · fiscal years 2021–2025 |
| Companies | 10 US-listed tech firms, present in every fiscal year |
| Passages | 16,264 (12,206 prose, 4,058 table) |
| Passage size | median 1,472 characters, largest 2,090 |
| Passages over the 512-token cap | 0.12% |
| Carry a section heading | 86% |

Every filing was checked against live EDGAR: 50 of 50 match on CIK, form, filing date, accession number and period of report, and none is missing a key Item.

Every passage was checked against the filing it came from. 32,934 of 32,934 table rows trace back to their source grid. Prose sentences are 94.4% verbatim against the source Item, and every remaining case is accounted for by a carried heading or a page-break repair. Zero paragraphs lost, zero duplicate chunk IDs, zero orphan passages, zero out-of-range table pointers, zero passages that cannot build a full citation.

Checked against XBRL: 65 of 65 sampled ground-truth figures are present in indexed passages, every one inside a table passage.

The corpus is scoped by **fiscal year, not filing year**, so a cross-company question about FY2024 reaches the same year for all ten firms. Preprocessing was scheduled for weeks 6–9 and finished in week 4.

## Architecture

| Layer | Responsibility | Status |
|---|---|---|
| L1 Acquire | EDGAR client, rate-limited, resumable manifest | Done |
| L2 Parse | Segment into Items, rebuild tables as grids | Done |
| L3 Chunk | Section-aware passages at 1,800 characters, metadata attached | Done |
| L4 Index | Dense vectors + BM25 + structured XBRL facts store | Next |
| L5 Retrieve | Metadata filter → BM25 ∥ dense → fuse → rerank | Planned |
| L6 Generate | LLM answers only from retrieved passages | Planned |
| L7 Verify | Citation resolution, numeric consistency, abstention | Planned |
| L8 Serve | Streamlit app, the live demo deliverable | Planned |

Query-time flow:

```
question
   ├─ understand : extract ticker, fiscal year, question type
   ├─ route      : numeric question ──────────► XBRL facts store ─┐
   └─ retrieve   : filter by metadata FIRST                       │
                     ├─ BM25   top 50 ─┐                          │
                     └─ dense  top 50 ─┴─ fuse (RRF) ─ rerank ─ top 8
                                                          │
                                    build grounded prompt ◄┘
                                                          │
                             LLM generates, citing sources as [1] [2]
                                                          │
                            resolve markers to chunk IDs, then verify
                                                          │
                                answer with citations, or abstain
```

Three design commitments explain most of the code:

1. **Metadata filtering is load-bearing, not decoration.** Apple's FY2024 risk factors and its FY2023 risk factors are near-identical in embedding space. The filter is applied *before* scoring, and the retrievers search inside it.
2. **The model never writes a citation.** It only ever emits an integer marker. Markers are resolved back to chunk IDs afterwards and the citation is rendered from the passage's own stored metadata, so the model cannot invent a company, a year or a URL.
3. **Numeric questions route to structured data.** Reported figures come from the XBRL facts store, with the supporting table passage retrieved to cite them. This removes a whole class of hallucination.

## Evaluation

The project is a comparative study, so every technique has to be measurable in isolation.

- **Benchmark.** 150 hand-written Q&A pairs, 25 per member, each with a gold answer, gold chunk IDs, two hand-picked hard negatives (a peer's near-identical boilerplate and the same company's prior-year filing), difficulty and reasoning-type labels, plus an unanswerable subset to test abstention. 20% double-annotated for inter-annotator agreement. A second set is generated mechanically from the XBRL facts store and reported separately, because it measures whether exact figures are findable rather than whether hard questions are answerable.
- **Retrieval metrics.** Recall@k, nDCG@10, MRR, hard-negative accuracy.
- **Answer metrics.** Faithfulness, citation precision and recall, correctness, abstention rate, latency, cost.
- **Ablation matrix.** C0 naive BM25 → C1 section-aware chunks → C2 dense → C3 hybrid → C4 metadata filter → C5 reranking → C6 decomposition and verification. Row C0 has to be the unimproved system, or the gain from section-aware chunking is invisible.

## Roadmap

| Milestone | Due | Scope |
|---|---|---|
| M0 — Pipeline Foundations | 10 Sep | L1–L3, delivered |
| M1 — Corpus Lock & Chunk Calibration | 18 Sep | Chunk size, overlap units, company count; requirement presentation |
| M2 — Retrieval Engine & Evaluation Harness | 25 Sep | L4–L6 behind one Retriever interface, rows C0–C4 |
| M3 — Grounded Answers & Streamlit App | 9 Oct | L7–L8; UI freezes on this date |
| M4 — Full Experiment Matrix & Code Freeze | 23 Oct | C0–C6, chunk-size sweep, regression tests, release tag |
| M5 — Demo Readiness & Handover | 6 Nov | Demo snapshot, smoke test, artefact archive |

Fortnightly from M2 onwards. The interim presentation on 16 October falls
between M3 and M4, so what is demoed there is the app M3 delivered the week
before rather than something built for the occasion. M5 lands a week before the
final presentation on 13 November, and that week is the buffer: building may run
past the interim, but nothing is scheduled to finish after 6 November.

## Decisions

Settled in [#54](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/54), merged 9 Sep:

- **Chunk size is 1,800 characters.** At the previous 4,000, a 512-token embedder would have truncated about half of every passage at embed time with no warning. Passages over 2,048 characters fell from 6.6% to 0.12%.
- **One unit, everywhere.** Budget and overlap are both characters, stated in `constants.py` and in the CLI help. No token-unit claim remains in the repo.

Still open:

1. **Corpus width.** 10 firms built, 10–20 in scope. Extending is a config change plus a pipeline run, but it doubles the benchmark's coverage burden.
2. **Index stack.** The blueprint names Qdrant + BGE-M3 + DuckDB; the tentative architecture names Chroma + Parquet. Not yet reconciled, and L4 depends on it.
3. **Generation.** Hosted API or fully local, and who funds and caps the budget. Generation is provider-agnostic with a local Ollama fallback, so this never blocks development or a demo.
4. **Demo latency.** The full pipeline is realistically 5–15 seconds per query.

## Team

Jarren Oh Ming Rui (lead) · Daryl Lim Jia Rong · Nicholas Low Jia Le · Poh Ting Yi · Tan An Qi · Wong Qian Qian Callista

Six workstreams: data engineering (L1), document intelligence (L2–L3), retrieval (L4–L6), generation (L6–L7), reliability and evaluation (L7 and benchmark), product and delivery (L8 and PM). Benchmark writing is shared, 25 questions each.
