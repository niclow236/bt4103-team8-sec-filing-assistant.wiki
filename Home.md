# AI-Powered SEC Filing Assistant

> Retrieval-augmented question answering over US SEC filings, where every answer cites the passage it came from — or states that the filings do not answer the question.

**Team 8** · BT4103 Business Analytics Capstone · NUS School of Computing · AY26/27 Semester 1
Sponsor: Prof Oh Hyelim · Final presentation **13 November 2026**

Setup and how to run the pipeline are in the [README](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#readme). The backlog is in [Milestones](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/milestones) and [Issues](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues), and the eighteen end-user stories behind them are in [User Stories](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/User-Stories).

*Page last reconciled against the code on 15 October 2026, at commit `993a104`.*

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

All eight layers are built, and every page of the app has merged. `streamlit run src/app/main.py` opens on Ask, with Browse, Compare and Results beside it. M3's last issue, the Results page ([#41](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/41)), merged on 11 October, two days after the milestone's due date. The hand-written benchmark holds 150 questions, and the interim presentation is on 16 October.

Merged since the last revision of this page, on 11 October:

- **The Results page** ([#124](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/124), closing [#41](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/41)) reads the runs saved under `results/` and calls no model. The team's questions and the generated XBRL questions each get their own tab, counts, metrics and charts. A run that was stopped or cut short is marked incomplete.
- **The 150th question** ([#160](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/160)). `nicholas-21` asks for Adobe's Digital Media annualized recurring revenue at the end of fiscal 2023: $15.17 billion. ARR is an MD&A figure, not an XBRL fact, so the facts store cannot answer it. The hard negative is the fiscal 2022 filing, which gives the same year-end as $13.97 billion before the 2023 filing restated it at new currency rates.
- **The README says the benchmark exists** ([#157](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/157)).

Merged between 5 and 11 October:

- **Evidence before the answer** ([#150](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/150), closing [#42](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/42)). Ask shows the retrieved passages as soon as retrieval finishes, and the answer streams into the space above them. If the model fails, the draft goes and the evidence stays. The page does not promise a time to evidence. That depends on index loading and retrieval.
- **The Browse page** ([#125](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/125), closing [#40](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/40)) reads `data/processed/` with no index and no model. Its company, year and Item menus only offer combinations that have passages. Three fixes followed: each panel is named for its own heading or table label ([#130](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/130)), so 61 of Apple's 64 FY2025 Item 8 tables no longer all read "Financial Statements"; a table renders as a grid, with the column-span repeats SEC filings carry collapsed so `$` and its amount stay in one column ([#131](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/131), [#153](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/153)).
- **The Compare page** ([#151](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/151), closing [#39](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/39)) runs one question through two configurations with the same answer model, and labels each retrieved passage Shared, Only left or Only right by chunk ID. One side failing leaves the other's answer up. C0 cannot be picked, since only the ablation runner can build it. Testing it turned up [#156](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/156), below.
- **The hand-written benchmark** ([#152](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/152)). The team sheet's questions are in `benchmark/questions.jsonl`, 150 of them since [#160](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/160), and every chunk ID in them resolves against the current corpus. The Evaluation section has the breakdown.
- **A table's figures are no longer lost when its rebuilt grid drops a cell** ([#136](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/136), closing [#134](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/134)). Meta's FY2021 grid came back with a bare `$` where the filing prints 14,879, and the chunker then dropped the prose copy as a duplicate, so the figure was in no passage. Twelve figures were lost that way. A flattened block is now dropped only when table cells cover every digit of every figure in it, and `verify` has a tenth check, *no figure lost*, which passes over 95,954 figures. Every member has to re-chunk and re-index after pulling this.
- **The chunk-size sweep** ([#135](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/135), closing [#45](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/45)) cut the corpus at 1,200, 1,800, 2,400 and 4,000 characters. On the prompt the app sends, 1,800 is at or beside the top for hybrid search and 4,000 is last. The decision below has the numbers.
- **Regression tests and CI.** [#133](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/133), closing [#49](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/49), added 331 tests and took coverage of `src/` from 79% to 94%. It also found that the chunker could cut the same filing two ways in two processes, which is fixed. Since [#139](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/139) the suite runs in GitHub Actions on every pull request, on Python 3.10 and 3.12, with no `data/` and no `.env`.
- **The E and G measurements** ([#121](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/121), closing [#46](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/46)) and **answer-quality metrics** ([#120](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/120), closing [#47](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/47)). Both are in Evaluation below.
- **Recall@k is plain recall** ([#141](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/141), closing [#140](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/140)). It divides by every supporting chunk, where it had divided by `min(supporting, k)`. No Recall figure reported so far moved, because no generated question has more than three supporting chunks.
- **Smaller fixes.** The Ask page no longer flags a correct paraphrase as unverified ([#132](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/132)). The groundedness check can only confirm wording copied from a passage, so it stays in the diagnostics and is off the answer card. The five follow-ups from the Ask page's review are done ([#129](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/129), closing [#123](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/123)).

Open for review: a second look at reranking ([#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155), for [#154](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/154)), which finds it does not help and recommends keeping C4, and the full C0–C6 matrix with the team's answer evaluation ([#158](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/158), for [#44](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/44)), which builds on #155. Both were run on the benchmark at 149 questions, before #160 and while the team's questions were still tagged hand-written or LLM-assisted, a split [#162](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/162) removes, so both are to be re-run on the 150 ([#161](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/161)). The re-measured chunk sweep ([#159](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/159), for [#147](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/147)) was closed unmerged on 12 October, so #147 is still open.

| Measure | Current state |
|---|---|
| Filings | 75 · Form 10-K · fiscal years 2021–2025 |
| Companies | 15 US-listed tech firms, present in every fiscal year |
| Passages | 28,313 (17,588 prose, 10,725 table) on a re-chunk with #136's chunker, made 8 October. The README gives 28,203 (10,615 table) for the same chunker over an older parse; see the note below |
| Passage size | median 1,180 characters, largest 2,090, smallest 84 |
| Passages over 2,048 characters | 0.07% |
| Carry a subsection heading | 77% |
| Hand-written benchmark, `benchmark/questions.jsonl` | **150** hand-written questions, all loading against the 28,313-passage build |
| Generated XBRL benchmark, `benchmark/generated.jsonl` | 12,579 questions on a full facts store; regenerated, not committed |
| Tests | 2,030 at `993a104`, passing in CI on Python 3.10 and 3.12 for #160, the last merge; line and branch coverage of `src/` 94% on 8 October, over 1,718 tests |
| Figures stated right, 48 draft questions, hybrid and Ministral 3 8B | 27, 28 and 28 of 28 over three runs, with no abstentions ([#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)); checked automatically, not yet by hand, and not yet re-run on the 150 |

Passage counts by Item: 8 → 11,841 · 1A → 4,891 · 7 → 4,054 · 15 → 2,849 · 1 → 2,623 · 7A → 433 · 16 → 363 · 5 → 308.

**Company selection is a parsing decision, not a market-cap decision.** Six large caps were tried and dropped because their filings cannot be split into citable Items: Intel and IBM answer Items 7 and 8 by cross-reference to a separately filed document; Applied Materials' Item 8 truncates at 8,650 characters, losing the financial statements; Qualcomm's Item 1 runs to 200,000 characters in FY2024 because the Item 1A boundary is missed, so its risk factors land under the wrong citation. NVIDIA and AMD were dropped earlier for the same class of reason.

**The first end-to-end test points at retrieval.** On 18 September the 48 draft questions were run through the real pipeline against four open-weight models on Mistral's free API ([write-up](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/blob/main/docs/mistral-free-tier-evaluation.md)). The right company, year and Item were retrieved for 44 of 48, but the expected figure reached the prompt for only 12 of the 28 figure questions: the right section comes back, the table row holding the number does not. Both Ministral models stated all 12 of those figures correctly and mostly abstained on the rest. The retrieval fixes, [#85](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/85)–[#89](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/89), have all merged. Re-run on 23 September at `FINAL_K` 16, the figure reached the prompt for 22 of the 28, and both Ministral models stated all 22. Ministral 3 8B gave 20 of them to the exact digit, and Ministral 3 14B gave 17. These checks are automatic; hand grading is still to do.

The corpus is scoped by **fiscal year, not filing year**, so a cross-company question about FY2024 reaches the same year for all fifteen firms. Preprocessing was scheduled for weeks 6–9 and finished in week 4.

> **Verify passes on the 15-company corpus, but the old counts are still the 10-company ones.** The 4 October rebuild passed all nine checks `verify` then had ([#121](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/121)), and #136's tenth check passes on its own. The specific counts on earlier revisions of this page (50 of 50 filings matching EDGAR, 32,934 of 32,934 table rows traced, 94.4% verbatim prose, 65 of 65 XBRL figures) were measured on the **10-company** corpus and have not been re-quoted for 15. Read them off a fresh `python -m src.pipeline verify` before any goes on a slide.
>
> **Two passage counts are in circulation.** The README says 28,203, which is #136's chunker over a parse from before the statement-title change. A full rebuild from current code gives 28,313, and the 150 questions load against it. #121 and #155 report 28,289, the full rebuild from before #136. Whichever build [#51](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/51) pins for the demo, its own count is the one to quote.

## Architecture

| Layer | Responsibility | Status |
|---|---|---|
| L1 Acquire | EDGAR client, rate-limited, resumable manifest | Done |
| L2 Parse | Segment into Items, rebuild tables as grids | Done |
| L3 Chunk | Section-aware passages: prose 1,800 characters, tables 720, both ≈450 tokens | Done |
| L4 Index | Chroma dense vectors + BM25 pickle + XBRL facts Parquet | Done |
| L5 Retrieve | Metadata filter → BM25 ∥ dense → RRF fuse | BM25, dense and hybrid done, each applying the metadata pre-filter and table boost ([#74](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/74)). The cross-encoder reranker was built ([#93](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/93)), measured and removed ([#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)), and measured again on the full benchmark in open PR [#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155) |
| L6 Generate | Question parsing, routing, decomposition, grounded prompt, streamed generation held to an answer schema | Done: `query.py`, `numeric.py`, `decompose.py`, `prompt.py`, `generate.py`; answers on Ollama or Mistral's API ([#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107)) |
| L7 Verify | Citation resolution, numeric consistency, abstention | Done: citation resolution ([#91](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/91)), numeric and groundedness checks ([#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94)), abstention ([#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)) |
| L8 Serve | Streamlit app, the live demo deliverable | Ask ([#119](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/119), evidence before the answer since [#150](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/150)), Browse ([#125](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/125)) and Compare ([#151](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/151)) are done, on the shared components, cached loaders and configuration registry ([#110](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/110)–[#112](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/112)), and so is Results ([#124](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/124)) |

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

A figure question the facts store can answer never reaches a model: the answer is the filed value, citing the table passage that prints it. That holds on C4 only. A configuration measured without the metadata filter clears the question's company and year before the facts lookup, so the lookup finds nothing and the question goes to the model ([#156](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/156)). A request for advice or a prediction, or for a figure of a company outside the corpus, is refused before anything is searched.

### The stack as built

Everything below is in `src/retrieval/constants.py`, `src/rag/constants.py` and `requirements.txt`, not aspiration.

| Component | Choice | Why |
|---|---|---|
| Dense index | **Chroma** 1.5.9, `data/index/chroma/`, cosine distance | Embedded, no server to run; filters applied inside the search via a `where` clause |
| Embedding model | **BAAI/bge-base-en-v1.5**, 768 dimensions, 512-token window | The 1,800-character chunk budget was calibrated to this window — about 450 tokens at four characters per token |
| Sparse index | **rank-bm25** 0.2.2, `data/index/bm25.pkl`, k1 = 1.5, b = 0.75 | Library defaults, left untuned on purpose: a baseline tuned harder than the alternatives is not a baseline. A question's words that appear in more than half the passages are left out, since `rank_bm25` gives them a floor weight above "revenue" ([#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)) |
| Table boost | 1.2 (`TABLE_BOOST`) | Swept, and swept again after the common-words change; 1.2 was the peak both times ([#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)) |
| Facts store | **Parquet**, `data/index/facts.parquet` | One file, no database to install; numeric questions are a lookup, not a search |
| Fusion | Reciprocal rank fusion, k = 60, equal weights, figure questions included | Rank-based, so a BM25 score and a cosine similarity never have to be put on one scale. Equal is measured, not a default: lowering BM25's weight lost figures, 20 of 28 in the top 8 at equal weights against 13 with dense alone ([#95](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/95)) |
| Candidate depth | 50 per method, narrowed to 16 (`FINAL_K`) | Measured in [#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99): going from 8 to 16 gets 79% of what going to 20 gets, and at 20 the largest prompt plus the answer no longer fits Ollama's 8,192-token window |
| Generator | **Ollama**, `llama3.2:3b`, by default; **Mistral's API**, `ministral-8b-2512`, with `LLM_PROVIDER=mistral`; through LangChain's `ChatOllama` and `ChatMistralAI` | Ollama needs no account, key or network, so it is the fallback. Mistral answers in about 2 s, where a team laptop took about 4 minutes at `FINAL_K` 16 |
| Answer shape | Pydantic `GroundedAnswer`, sent to Ollama as the output format and to Mistral as a strict `json_schema` response format; prompt `grounded_v4` | The schema only admits the source numbers the prompt showed, so the model cannot cite a source it was not shown |
| Context window | 8,192 tokens on Ollama, set on every request; answers capped at 1,024 tokens | Ollama silently cuts an over-long prompt from the front. At `FINAL_K` 16 the largest prompt measured is 6,306 tokens, so it fits with the answer cap beside it (7,330) |
| Reranker | None. `cross-encoder/ms-marco-MiniLM-L-6-v2` was built ([#93](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/93)) and removed ([#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)) | Reranking hybrid's top 50 lost a figure on the hand-written questions (27 of 28 against 28), moved the median rank of the expected figure from 1 to 4.5, and its 11 gains against 7 losses on 225 benchmark questions cannot be told from no change. The README's retrieval section has the full table. Measured again on 12,728 questions in open PR [#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155), it lowered nDCG and MRR on both the hand-written and the generated sets |
| App configuration | **C4**, hybrid with the metadata filter, built through `src/stack.py` | The configuration with the most figures right on the test questions (26 of 28 against BM25's 23 when chosen). Any configuration a run under `results/` measured can be picked in the sidebar ([#112](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/112)) |

Vectors are normalised at encode time and scored by cosine, and a context header — company, ticker, fiscal year, form, Item, title — is prepended **at embed time only** and never stored. A table passage of bare figures embeds nowhere useful on its own; the header fixes that without letting our own annotation end up inside a citation.

Score thresholds (`MIN_BM25_SCORE` and friends) are all `None` deliberately. A threshold invented before the benchmark exists is a magic number with a confident name.

Three design commitments explain most of the code:

1. **Metadata filtering is load-bearing, not decoration.** Apple's FY2024 risk factors and its FY2023 risk factors are near-identical in embedding space. The filter is applied *before* scoring, and the retrievers search inside it.
2. **The model never writes a citation.** It only ever emits an integer marker. Markers are resolved back to chunk IDs afterwards and the citation is rendered from the passage's own stored metadata, so the model cannot invent a company, a year or a URL.
3. **Numeric questions route to structured data.** Reported figures come from the XBRL facts store, with the supporting table passage retrieved to cite them. This removes a whole class of hallucination.

## Evaluation

The project is a comparative study, so every technique has to be measurable in isolation.

- **Benchmark.** The plan was 150 hand-written Q&A pairs, 25 per member, each with a gold answer, gold chunk IDs, two hand-picked hard negatives (a peer's near-identical boilerplate and the same company's prior-year filing), difficulty and reasoning-type labels, plus an unanswerable subset to test abstention, and 20% double-annotated for inter-annotator agreement. A second set is generated mechanically from the XBRL facts store and reported separately, because it measures whether exact figures are findable rather than whether hard questions are answerable.
  **`benchmark/questions.jsonl` holds 150 hand-written questions** ([#152](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/152), merged 10 October, and [#160](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/160), which added the 150th on 14 October), from 21 to 28 per member. Every question has an expected answer and a difficulty (79 easy, 61 medium, 10 hard). By type: 88 numeric, 44 factual, 10 temporal, 4 comparative and 4 unanswerable, each the label `parse_question` gives it, which a CI test checks. Two parts of the plan fell short: 27 of the 150 carry hard negatives, not all of them, and the unanswerable subset is 4 questions, too few to measure abstention on alone. Nothing records double annotation.
  The loader (`src/evaluation/benchmark.py`, `benchmark/schema.md`) rejects missing fields, duplicate question IDs and any chunk ID absent from the current corpus. A re-chunk that renames chunks will make it refuse the file until the IDs are remapped.
  The generated set is built ([#96](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/96)). `python -m src.retrieval benchmark` writes 12,579 questions to `benchmark/generated.jsonl` from a full facts store, one for each current-year fact whose value appears in a passage of its filing. It is regenerated rather than committed, because re-chunking renames every chunk it points at.
- **Retrieval metrics.** Recall@k, nDCG@10, MRR, hard-negative accuracy. Built in `src/evaluation/metrics.py` ([#97](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/97)), each worked out by hand in its tests ([#133](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/133)). Recall divides by all the supporting chunks since [#141](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/141).
  The first retrieval figures on the hand-written questions are in open PR [#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155). C4 at a cutoff of 16 has Recall 0.836, nDCG 0.619 and MRR 0.569 over the 123 answerable hand-written questions, and 0.652, 0.472 and 0.476 over the 12,579 generated ones. It ran on the 149 questions there were before #160.
- **Answer metrics.** Faithfulness, citation precision and recall, correctness, abstention rate, latency, cost. So far the answer harness, `python -m src.evaluation`, reports abstention rates, overall and separately for answerable and unanswerable questions ([#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)), with each row's citation checks, latency and route. Since [#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113) every answer also goes through `verify_answer`, and the report counts answers by their worst figure: a mismatch, then a figure that could not be checked, then supported. The rest merged in [#120](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/120) on 7 October. Citation precision and recall count distinct cited chunk IDs against the gold ones. Faithfulness and correctness are scored from 0 to 1 by a model judge, run only with `--judge` and recorded with its reasons, so they are model judgements to be checked against a human read. Each query also records time per stage and, given token prices on the command line, its API cost. No answer-quality run on the 150 questions is merged yet. Open PR [#158](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/158) has one for every row of the matrix, run on 149. A busy provider is asked again without repeating the retrieval ([#118](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/118)), and a stopped run still writes every answer before it ([#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107)).
- **Ablation matrix.** C0 naive BM25 → C1 section-aware chunks → C2 dense → C3 hybrid → C4 metadata filter → C5 reranking → C6 decomposition and verification. Row C0 has to be the unimproved system, or the gain from section-aware chunking is invisible. The runner for C0–C4 is built ([#101](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/101)), with C0 a fixed-window BM25 over whole filings rather than the section-aware index, and C1–C4 are now named in `src/stack.py`, which the app builds from too ([#112](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/112)). No run of the matrix is merged yet. Open PR [#158](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/158), for [#44](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/44), runs all seven rows over the team's questions and the 12,579 generated ones, with C0 rebuilt from the processed passages as fixed 1,800-character windows, and C5 and C6 marked experimental. C4 stays the app's configuration. It depends on #155 and has not been reviewed. For C5, [#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155) put the MiniLM cross-encoder back as an opt-in configuration and measured it against C4 on 12,728 questions, with the pass marks set before the run. It lowered nDCG on the hand-written questions by 0.090 (95% interval −0.160 to −0.031) and on the generated ones by 0.055, and MRR fell on both, while Recall rose by about 1.4 points on each. It fails, and the PR proposes reporting C5 as a reranker measured and rejected. Decomposition and verification, for C6, are built.
- **Model ablations.** Encoders E1–E3 (BGE base, MiniLM, E5 base) and generators G1–G2 (`llama3.2:3b` locally, `ministral-8b-2512` hosted), measured on the full corpus in [#121](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/121), merged 7 October. Over 1,500 generated questions at a cutoff of 10, E5 led every metric in both hybrid and dense-only search: hybrid Recall 0.600 against BGE's 0.587 and MiniLM's 0.578. MiniLM reads 256 tokens and cut 55% of passages short. The app stays on BGE, since a single run with gaps this small should not move a model choice. Over 30 questions with the facts store off, Mistral's median generation was 1.8 s against Ollama's 28.8 s on an M1 Mac. The figure checker found 7 mismatches among Ollama's 29 answers and 8 among Mistral's 28, so neither is a quality winner on this sample.
- **Chunk size.** Measured in [#135](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/135); see the decision below.

Run traceability is by log file rather than by config directory: every download, parse and chunk run copies its terminal output to `logs/<command>-<timestamp>.log`, and `data/processed/` records the chunker settings that produced it, so a passage count on a slide traces to the run that produced it. Ablation runs are kept the same way. The runner writes each one to its own `results/<run-id>/`, with per-question results, summaries and the settings that reproduce it, and refuses to overwrite an existing run.

## Roadmap

| Milestone | Due | Scope |
|---|---|---|
| M0 — Pipeline Foundations | 10 Sep | L1–L3, delivered |
| M1 — Corpus Lock & Chunk Calibration | 18 Sep | Chunk size, overlap units, company count; requirement presentation — delivered |
| M2 — Retrieval Engine & Evaluation Harness | 25 Sep | L4–L6 behind one Retriever interface, rows C0–C4 — delivered |
| M3 — Grounded Answers & Streamlit App | 9 Oct | L7–L8; UI freezes on this date. Delivered, the Results page two days late on 11 October |
| M4 — Full Experiment Matrix & Code Freeze | 23 Oct | C0–C6, chunk-size sweep, regression tests, release tag |
| M5 — Demo Readiness & Handover | 6 Nov | Demo snapshot, smoke test, artefact archive |

Fortnightly from M2 onwards. The interim presentation on 16 October falls
between M3 and M4, so what is demoed there is the app M3 delivered the week
before rather than something built for the occasion. M5 lands a week before the
final presentation on 13 November, and that week is the buffer: building may run
past the interim, but nothing is scheduled to finish after 6 November.

The GitHub milestones carry the same dates. At this revision M0–M2 are closed. M3 has all 43 of its issues closed, the last being the Results page ([#41](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/41)) on 11 October, though the milestone itself has not been closed. M4, due 23 October, has 23 issues closed and 7 open: the full matrix ([#44](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/44)), results reporting ([#48](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/48)), the code freeze ([#50](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/50)), CI on every push to `main` ([#142](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/142)), failing the real-tokenizer test in CI rather than skipping it ([#143](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/143)), and committing the sweep as re-measured on `main`'s chunker ([#147](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/147), whose PR [#159](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/159) was closed unmerged), and re-running #155 and #158 on the 150 questions ([#161](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/161)). M5's 5 are all open, two of them CI tidying ([#145](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/145), [#146](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/146)). Two issues have no milestone: the C5 re-evaluation ([#154](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/154)) and the facts route on C1–C3 ([#156](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/156)).

## Decisions

### Which LLM to use

**Decided, 19 October 2026: the hosted app and the demo answer with Qwen 3.6 35B on SOCLAAS, and Mistral is the fallback.** SOCLAAS reached `main` the same day, in [#177](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/177). Setting the hosted app up on it, and a key for each presenter, was [#179](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/179), closed 28 October.

| Job | Model | Provider | Why |
|---|---|---|---|
| Answering, in the app, the demo and new evaluation runs | `qwen3.6:35b` | SOCLAAS | Most correct generator tested: judged correctness 0.878 against Ministral's 0.818 on the 150 team questions, over the same passages. Same abstentions, no malformed answers, median 1.0 s. Free to the team, within 90 requests a minute ([SOCLAAS API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/SOCLAAS-API-Test)) |
| Fallback, when SOCLAAS is down or a limit is hit | `ministral-8b-2512` | Mistral | Today's hosted model, 0.818 on the same test. One click away in the app's sidebar |
| No network at all | `llama3.2:3b` | Ollama | Needs no key or connection, but takes minutes an answer on a laptop. A last resort |
| Judging evaluation runs | `ministral-8b-2512` | Mistral | Every recorded score was judged by it. A new row is only comparable with them under the same judge, so changing it means re-judging every row |

How to switch: make a key with your School of Computing (SoC) account at [soclaas-portal.comp.nus.edu.sg](https://soclaas-portal.comp.nus.edu.sg), then set `LLM_PROVIDER=soclaas` and `SOCLAAS_API_KEY=<your key>` in your own `.env`. The app then opens on SOCLAAS, and Mistral and Ollama stay in the sidebar. Leave `LLM_MODEL` unset, since the code pins `qwen3.6:35b` by its ID, never SOCLAAS's `default` alias. Ollama stays the code's default provider, so a fresh clone with no keys still runs.

The hosted app will be handed over to Prof Oh and run on her SOCLAAS key, with a Mistral key on the host for the fallback. Each presenter answers with their own key. SOCLAAS's limits are per SoC account, not per key: 90 requests a minute and $80 a day by default. A question on Ask makes at most one SOCLAAS request and a comparison on Compare makes two. A refused question, a facts-store answer and an empty search make none, and the app never retries. So one account allows about 90 questions or 45 comparisons a minute ([#199](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/199)). The prompts hold only public SEC filings and the user's question, so the team has not pursued what SOCLAAS keeps of them.

### Earlier decisions

Settled in [#54](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/54), merged 9 Sep:

- **Chunk size is 1,800 characters.** At the previous 4,000, a 512-token embedder would have truncated about half of every passage at embed time with no warning. Passages over 2,048 characters are now 0.07%. The sweep in [#135](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/135), merged 8 October, measured what had been reasoned. Given the same number of passages a larger passage ranks better, because it is more text: BM25 finds a supporting passage in the top 10 for 63.4% of 1,490 questions at 1,200 characters and 71.9% at 4,000. Given the room in the prompt the app sends, 4,000 is last for all three retrievers, and hybrid is level at 1,200, 1,800 and 2,400 (79.5%, 80.2%, 80.3% over the FY2025 filings). bge reads only the first 512 tokens of 2.5% of passages at 2,400 and 52.8% at 4,000. So 1,800 stays. The dense and hybrid rows cover the 15 FY2025 filings only, and every question in the sweep is a generated figure lookup.
- **One unit, everywhere.** Budget and overlap are both characters — 1,800 and 300 — stated in `constants.py` and in the CLI help. No token-unit claim remains in the repo.

Settled since:

- **Corpus width: 15 firms.** Chosen by whether a filing parses into citable Items, not by market capitalisation. 75 filings, rectangular across fiscal years 2021–2025.
- **Index stack: Chroma + bge-base-en-v1.5 + rank-bm25 + Parquet.** This closes the discrepancy between the architecture blueprint (Qdrant + BGE-M3 + DuckDB) and the tentative architecture (Chroma + Parquet). The code went with the embedded options, and the blueprint has been corrected to match rather than the other way round.

- **Answers are held to a schema, and the model never writes a citation.** Settled in [#79](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/79), 16 Sep. A Pydantic schema is passed to the model as its output format, so a source number outside the prompt's sources cannot be decoded. Generation ran only on Ollama at first. Mistral was added beside it in #107, below.

- **Mistral answers beside Ollama, chosen with `LLM_PROVIDER`.** Decided in [#106](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/106) and built in [#107](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/107), merged 1 Oct. Ollama stays the default, and it is what a demo falls back to if the key or the connection fails, since it needs no account, key or network. Each member answers with their own Mistral key.
  The case for a hosted model is speed. On a team laptop, `llama3.2:3b` took 2.3–3.4 minutes per answer at `FINAL_K` 8 and about 4 at 16, almost all of it reading the prompt. A 2 GB GPU is 4.4× *slower* than the CPU, because Ollama places only 3 of 29 layers on it ([#81](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/81)). Mistral's free API answers in a median of 2.2 s end to end.
  The default model is Ministral 3 8B, where the 18 September test recommended the 14B. At `FINAL_K` 16 the two stated the same 22 figures. The 8B gave more of them to the exact digit (20 against 17) and abstained less (2 against 4), and the free plan allows it 188 requests a minute against the 14B's 30.
  Three alternatives were tested and none did better. A local Qwen, the no-API-key option, read figures nearly as well but took a median of 25.8 s on an M2 Mac and invented a figure on 14 of the 16 questions the passages could not answer ([Local Qwen Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Local-Qwen-Test)). Google's Gemini free plan allows 20 requests a day per model and was mostly too busy to answer ([Gemini API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Gemini-API-Test)). On Groq's free plan, GPT-OSS 120B and Qwen 3.8 27B stated the same figures as Ministral 3 14B on the 59 answers that came back. But the quota could not finish the 48 questions, and Groq cannot stream an answer held to the schema ([Groq API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Groq-API-Test)).
  A fourth did better. Qwen 3.6 35B on NUS SoC's SOCLAAS API, answering the 150 team questions over the same passages as the C4 row and judged by the same model, raised judged correctness from 0.818 to 0.878 (36 questions better, 16 worse, p = 0.008), with the same abstentions and a median of 1.0 s against 1.65 s ([SOCLAAS API Test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/SOCLAAS-API-Test)). SOCLAAS became a third provider in [#177](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/177), merged 19 Oct, and the team decided the same day that the hosted app answers with it ([Which LLM to use](#which-llm-to-use)).
- **`FINAL_K` is 16, and the fusion weights stay equal.** Both were measured rather than assumed, in [#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99) and [#95](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/95). The stack table above has the numbers.
- **Figures are checked after generation.** Every model rounded figures despite the prompt's rule to quote them exactly. Since [#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94), `verify_answer` checks each figure in an answer against the passages its sentence cites and, for a figure question, against the facts store. A rounded figure is accepted at the precision it shows. One that disagrees is flagged, and one the evidence cannot settle is marked unverified rather than passed.
- **No reranker.** Removed in [#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113), merged 4 Oct, after it was measured against hybrid and did not put more answers in front of the model. Hybrid's top 16 is the shortlist.
- **The app and the harness build from one registry.** Settled in [#112](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/112), merged 3 Oct. A configuration is named once in `src/stack.py`, and the app opens on C4.
- **The answer model is picked in the app, and keys stay personal.** Since [#119](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/119), merged 5 Oct, the sidebar switches between Ollama and Mistral for a browser session and uses the `MISTRAL_API_KEY` in the presenter's own `.env`.
- **The app stays on BGE.** E5 base led BGE by about a point of Recall in [#121](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/121), on one run of generated figure questions. That is too small a gap, from too narrow a set, to re-index the corpus for.
- **The answer card does not show the groundedness check.** Since [#132](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/132), merged 7 Oct, a paraphrase is not flagged as unverified, because the check can only confirm wording copied from a passage. Unresolved citations, malformed output and figure mismatches are still flagged.
- **Every pull request runs the test suite.** Since [#139](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/139), merged 8 Oct. Making the check required before a merge is a branch rule the repository owner has not turned on.

Still open:

1. **How the C5 row is reported.** [#44](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/44) still lists C0–C6. [#155](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/155) proposes a row for the MiniLM reranker, measured on the full benchmark and rejected, and asks the team to agree to that by approving the PR. [#158](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/158) keeps C5 in the matrix as an experimental row.
2. **Whether C1–C3 use the facts store.** At present only C4 does ([#156](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/156)). Either the README and code comments say the facts route needs the metadata filter and the ablation numbers stand, or the lookup reads the parsed question's company and year, and C1–C3 must be measured again. On Compare, a figure question set C1 against C4 currently compares the model with the facts store, not one retriever with another.

## Team

Jarren Oh Ming Rui (lead) · Daryl Lim Jia Rong · Nicholas Low Jia Le · Poh Ting Yi · Tan An Qi · Wong Qian Qian Callista

Six workstreams: data engineering (L1), document intelligence (L2–L3), retrieval (L4–L5), generation (L6), reliability and evaluation (L7 and benchmark), product and delivery (L8 and PM). Benchmark writing is shared, 25 questions each.
