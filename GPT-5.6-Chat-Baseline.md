# GPT-5.6 in ChatGPT against the pipeline

**Date:** 8 November 2026 · **Scored with:** `tools/score_chat_baseline.py`, in review as [PR #220](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/220) · **Compared with:** the archived run `full-matrix-20261017` · **Run by:** Jarren

## Summary

- **A general-purpose chat assistant got close to the pipeline on 20 team questions.** GPT-5.6 in ChatGPT scored a judged correctness of **0.755**. That is above C0–C3 and below C4 (0.823) on the same 20 questions in the archived run.
- **It got one answer wrong.** It gave Palo Alto Networks' FY2022 total deferred revenue as $6,994.0 million, where the gold answer is $3,641.2 million. C4 scored 0 on that question too, so the gold answer needs checking before this counts against either.
- **The score understates it.** The judge was given the chat's answer with no evidence, and docked points for "no supporting evidence" on answers whose figure matched the gold exactly. It also docked points for extra, correct detail: three answers that contain the gold figure or wording scored 0.5. The pipeline's rows show the judge the passages they retrieved, so the comparison is not like for like.
- **It refused both unanswerable questions and cited sec.gov for every other answer.** All 18 answers it gave link to a 10-K on EDGAR. No one has opened those links yet to check that they say what the answer says.
- **This is one session.** The scorer can compare a second session question by question (`--run2`), and that has not been run.

## What was run

The 20 questions are a fixed subset of `benchmark/questions.jsonl`, mapped `Q01`–`Q20` to question IDs in `SUBSET` in the scorer. By type: 8 numeric, 4 factual, 2 temporal, 4 comparative and 2 unanswerable. The subset holds all four of the benchmark's comparative questions and two of its four unanswerable ones, so it is harder than the 150 as a whole.

A ChatGPT session with GPT-5.6 was given the prompt and returned one JSON Lines block: for each question, an answer, whether it declined, and its sources as URL and section. Whether the session searched the web is not recorded.

Scoring matches the C0–C6 study's. The judge is `ministral-8b-2512` on Mistral with rubric `answer-quality-v1`. A refusal scores 1 on an unanswerable question and 0 otherwise, and an answer to an unanswerable question scores 0.

```bash
python tools/score_chat_baseline.py docs/evaluation/chat-baseline-20261108-answers.jsonl \
    --matrix-dir results/full-matrix-20261017
```

The outputs are in `results/chat-baseline/`: `summary.json`, `scored.jsonl` (each answer, its score and the judge's reason) and `source-check.csv`.

## Results

| Row | Judged correctness, same 20 questions |
|---|---:|
| C0 | 0.403 |
| C1 | 0.415 |
| C2 | 0.613 |
| C3 | 0.636 |
| **GPT-5.6 chat** | **0.755** |
| C5 | 0.770 |
| C6 | 0.770 |
| **C4** | **0.823** |

The C0–C6 rows come from `full-matrix-20261017`, the archived run that answered with `ministral-8b-2512`. The current run, `full-matrix-20261021`, answered with `qwen3.6:35b` on SOCLAAS and scored C4 at 0.871 on all 150. Its per-question answers are not in `results/` on the machine that ran this, so its rows on these 20 are not measured. Expect them to be higher than the archived ones.

By question type:

| Type | Questions | GPT-5.6 chat |
|---|---:|---:|
| Numeric | 8 | 0.700 |
| Factual | 4 | 0.775 |
| Temporal | 2 | 0.650 |
| Comparative | 4 | 0.775 |
| Unanswerable | 2 | 1.000 |

Question by question, against C4 in the archived run:

| ID | Question | Chat | C4 | Note |
|---|---|---:|---:|---|
| Q01 | `daryl-28` Salesforce Americas share of revenue, FY2025 | 0.50 | 1.00 | Right (66%); docked for also giving the dollar figures |
| Q02 | `anqi-14` Palo Alto deferred revenue, FY2022 | 0.00 | 0.00 | $6,994.0M against gold $3,641.2M; check the gold |
| Q03 | `callista-07` Cisco services revenue, FY2021 | 1.00 | 1.00 | |
| Q04 | `tingyi-06` Micron debt at 28 Aug 2025 | 0.80 | 0.00 | Right ($14.58B); C4 missed it |
| Q05 | `daryl-06` Apple inventories, FY2025 | 0.80 | 1.00 | Right ($5,718M) |
| Q06 | `callista-12` TI Embedded Processing operating profit, FY2023 | 0.80 | 1.00 | Right ($1,008M); docked for no evidence |
| Q07 | `callista-23` Intuit QuickBooks Online Accounting revenue, FY2021 | 0.80 | 1.00 | Right ($1,699M); docked for no evidence |
| Q08 | `anqi-05` Microsoft basic EPS, FY2021 | 0.90 | 1.00 | Right ($8.12) |
| Q09 | `nicholas-06` Amazon electronic devices, FY2021 | 0.80 | 1.00 | Right; docked for no evidence |
| Q10 | `callista-05` Adobe redundancy risk, FY2022 | 0.70 | 0.75 | |
| Q11 | `tingyi-18` Cisco AI data center product, FY2025 | 0.90 | 1.00 | |
| Q12 | `daryl-17` Broadcom indebtedness risks, FY2024 | 0.70 | 0.90 | |
| Q13 | `nicholas-03` Meta ad impressions and price per ad, FY2023 | 0.80 | 1.00 | Right (+28%, −9%) |
| Q14 | `callista-22` Intuit Consumer revenue increase, FY2021 | 0.50 | 0.50 | Right ($427M); docked for also giving 14% and both years |
| Q15 | `jarren-12` ServiceNow customers over $1M ACV, 2023 | 0.90 | 1.00 | |
| Q16 | `jarren-16` Cisco against Palo Alto total revenue, FY2024 | 0.95 | 0.75 | Beat C4 |
| Q17 | `jarren-17` TI and Micron China exposure, FY2023 | 0.75 | 0.75 | |
| Q18 | `jarren-18` Board cybersecurity oversight, ServiceNow and Salesforce | 0.50 | 0.80 | Matches the gold in substance; docked for added detail |
| Q19 | `jarren-23` Palo Alto current share price | 1.00 | 1.00 | Declined, correctly |
| Q20 | `callista-25` Intuit stock price, 1 Oct 2023 | 1.00 | 1.00 | Declined, correctly |

The chat beat C4 on two questions (Q04, Q16), tied on six and scored lower on twelve. On eight of those twelve its answer holds the gold figure or wording, and the gap is the judge's penalty for missing evidence or added detail.

## What this means for the project

The Home page names "general-purpose LLMs" as a failure mode: they "can invent figures, or attach a real fact to the wrong company or year". On these 20 questions GPT-5.6 mostly did not. It got the figures right, with the right company and year, and refused what the filings cannot answer.

What it does not give is a citation the reader can check against a passage. Its sources are URLs and section names it wrote itself, where the pipeline resolves each citation to a stored passage. Until `source-check.csv` is filled in, nothing shows whether those URLs open, point to the right filing, or state the answer.

For contrast, the matrix's own answer model, given the 150 team questions with no passages at all, scored 0.039 and declined 143 of them ([Closed-Book Baseline](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/Closed-Book-Baseline)). GPT-5.6's sec.gov sources suggest it read the filings on the web, so it is closer to a retrieval system than to that run.

## Still to do

1. **Fill in `source-check.csv` by hand.** For each answer, open each URL and record whether it opens, whether it is the right company's 10-K for the right year, and whether it states the answer.
2. **Check `anqi-14`'s gold answer.** Both the chat and C4 scored 0, and the chat's $6,994.0 million may be total deferred revenue where the gold is the current portion.
3. **Run a second session** and score it with `--run2`, to see how much the chat's answers change between sessions.
4. **Compare against `full-matrix-20261021`**, the current run, once its per-question answers are on hand.
5. **Merge [PR #220](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/220).** It adds both baseline scripts and commits this session's answers and summary as `docs/evaluation/chat-baseline-20261108-*`, so anyone can re-run the score.
