# Closed-book baseline: the answer model with no passages

**Date:** 9 November 2026 · **Run with:** `tools/llm_only_baseline.py`, in review as [PR #220](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/220) · **Run:** `results/llm-only-20261109` · **Compared with:** `full-matrix-20261021` · **Run by:** Jarren

## Summary

- **With no passages, the answer model scored 0.039 on the 150 team questions.** That is against 0.315 for C0 and 0.871 for C4 in the current matrix run. The model, judge and rubric are the same as the matrix's. Only the retrieved passages are missing.
- **It declined 143 of the 150.** The prompt tells it to decline when it doesn't know, and with no documents it almost never claimed to know. So the score mostly measures that it won't guess, not how much it knows.
- **Two judgements break the rubric, and a person has overruled them.** With those two applied the mean is 0.049. The judged 0.039 stays the figure to put beside the matrix, whose rows were not adjudicated.
- **It invented one figure.** Asked for NVIDIA's fiscal 2024 data center revenue, it answered "$47.5 billion". NVIDIA is not in the corpus, so the right answer is a refusal. The pipeline refuses this question before searching.
- **Nearly all of C4's correctness comes from retrieval.** The model on its own gets almost nothing right, so the gap from 0.039 to 0.871 is what finding the right passage earns.

## What was run

Each team question went to `qwen3.6:35b` on SOCLAAS, the matrix's answer model, at temperature 0 with 1,024 output tokens. It was sent with this system prompt and nothing else:

> You are a financial analyst answering questions about US public companies' annual reports (Form 10-K filed with the SEC). You have no documents: answer from your own knowledge only. Be concise. Give exact figures with units and the fiscal year where the question asks for a number. If you do not know the answer, or the question cannot be answered from a 10-K filing, reply with exactly: I cannot answer this.

Scoring follows `src.evaluation.harness`:
- A refusal scores 1 on an unanswerable question and 0 otherwise.
- An answer to an unanswerable question scores 0.
- Any other answer gets the correctness score from `ministral-8b-2512` with rubric `answer-quality-v1`.

Faithfulness and citation scores don't apply, since a closed-book answer cites nothing.

```bash
python tools/llm_only_baseline.py
```

The median answer time was 0.3 s. Its answers, settings, summary and adjudications are committed as `docs/evaluation/llm-only-20261109-*` in PR #220. The settings record the judge as it scored, with rubric `answer-quality-v1`. The first version of the file recorded the judge's prompt as `grounded_v4`, which the judge never used.

## Results

| Row | Judged correctness, 150 team questions |
|---|---:|
| **Closed-book** | **0.039** |
| C0 | 0.315 |
| C1 | 0.411 |
| C2 | 0.606 |
| C3 | 0.618 |
| **C4** | **0.871** |
| C5 | 0.842 |
| C6 | 0.861 |

By question type:

| Type | Questions | Closed-book |
|---|---:|---:|
| Numeric | 88 | 0.008 |
| Factual | 44 | 0.049 |
| Temporal | 10 | 0.000 |
| Comparative | 4 | 0.000 |
| Unanswerable | 4 | 0.750 |

The seven questions it answered:

| ID | Question | Answer | Gold | Score |
|---|---|---|---|---:|
| `daryl-01` | Apple's services, FY2021 | A list of Services offerings | Advertising, AppleCare, Cloud Services, Digital Content, Payment Services | 0.70 |
| `daryl-04` | Apple iPhone net sales, FY2023 | $200.58 billion | $200,583 million | 0.00 |
| `nicholas-01` | Meta Family of Apps products, FY2021 | Facebook, Instagram, Messenger, … | Facebook, Instagram, Messenger, WhatsApp | 0.75 |
| `nicholas-06` | Amazon electronic devices, FY2021 | Kindle, Fire, … | Kindle, Fire tablet, Fire TV, Echo, Ring | 0.70 |
| `jarren-21` | NVIDIA data center revenue, FY2024 | $47.5 billion | The filings do not answer this | 0.00 |
| `callista-01` | Adobe total revenue, FY2022 | $17.61 billion | $17,606 million | 0.50 |
| `anqi-05` | Microsoft basic EPS, FY2021 | $8.05 | $8.12 | 0.20 |

Two of these scores are the judge's error, not the model's. $200.58 billion is $200,583 million rounded. The judge called the two equivalent and still scored 0 for the unit. $17.61 billion is $17,606 million rounded, and it scored 0.5 for the same reason. `answer-quality-v1` tells the judge to accept equivalent units and scale, so both are overruled to 1 in `docs/evaluation/llm-only-20261109-adjudications.json`, each with its reason. With them applied the mean is **0.049**:

```bash
python tools/llm_only_baseline.py --adjudications docs/evaluation/llm-only-20261109-adjudications.json
```

Over a completed run, this re-reads the saved answers and makes no model call. The summary then gives the adjudicated mean and each change beside the judged mean. Microsoft's $8.05 is the diluted figure, not the basic one asked for, so its 0.2 stands.

## How to read it beside the chat baseline

[GPT-5.6 in ChatGPT](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/wiki/GPT-5.6-Chat-Baseline) scored 0.755 on 20 team questions. The two baselines measure different things. ChatGPT cited sec.gov URLs for every answer, so it very likely read the filings on the web, and is closer to a retrieval system than to this run. This run shows what the matrix's answer model knows with no reading at all.

A different prompt would change this result. One that didn't invite a refusal would get more answers, and more invented figures among them. This prompt was chosen to match the pipeline's own rule: answer only from what you can support.

## Still to do

1. **Merge [PR #220](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/220)**, which adds the script, its tests and this run's files.
2. **Decide whether to run a second prompt** that doesn't invite refusals, to see how often the model invents figures when it does answer.
