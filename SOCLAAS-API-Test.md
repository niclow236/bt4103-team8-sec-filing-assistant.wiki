# SOCLAAS API: Qwen 3.6 35B against Ministral

**Date:** 16–19 October 2026 · **Issue:** [#163](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/163) · **Branch:** `feature/163-soclaas-provider`, from `main` at `24affc3`, merged in [PR #177](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/177) on 19 October · **Run by:** Jarren

## Summary

- **Qwen 3.6 35B on SOCLAAS was more correct than Ministral 3 8B on Mistral, and faster.** We tested it on the 150 team questions, over the same retrieved passages and with the same judge. Judged correctness rose from 0.818 to 0.878. Qwen did better on 36 questions and worse on 16, and a sign test puts the gap at p = 0.008. Median generation time fell from 1.65 s to 1.00 s.
- **It is as careful about what the filings don't say.** Both abstained on all four unanswerable questions and on one of the 146 answerable ones. Neither produced a malformed answer, cited a source it wasn't shown, or hit the 1,024-token output limit.
- **Decision, 19 October: the hosted app and the demo answer with SOCLAAS and `qwen3.6:35b`, with Mistral as the fallback.** Its limits fit the project: 90 requests a minute and an $80 daily budget per user, and every request so far has cost SoC about $0.002 and us nothing. Each presenter answers with their own key, and the hosted app will be handed over to Prof Oh and run on her key ([#179](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/179), closed 28 October). A question makes at most one request, so one account allows about 90 questions a minute.
- **Getting started:** SOCLAAS is a third provider in the code: `LLM_PROVIDER=soclaas` and a `SOCLAAS_API_KEY` in `.env`. The app's sidebar offers it beside Ollama and Mistral.

## What SOCLAAS is

SOCLAAS is NUS School of Computing's LLM gateway "for teaching, learning, experiments, and prototypes", at `https://soclaas-api.comp.nus.edu.sg/v1`. It speaks OpenAI's API, so the code reaches it through LangChain's `ChatOpenAI`. It answers off campus without the VPN. Keys are made at [soclaas-portal.comp.nus.edu.sg](https://soclaas-portal.comp.nus.edu.sg) with a School of Computing (SoC) account, which you can activate at [mysoc.nus.edu.sg/~newacct](https://mysoc.nus.edu.sg/~newacct) if you have not. On 18 October neither the portal nor SoC's [getting-started guide](https://dochub.comp.nus.edu.sg/cf/guides/soclaas/start) loaded off campus while the API did, so you may need to be on campus or on the VPN to make the key.

## Limits and cost

SOCLAAS's usage page says it records each user's API usage for reporting, quotas and auditing, and rejects a request once a limit is passed. The default limits:

| Limit | Default |
|---|---|
| Requests | 90 a minute |
| Usage budget | $80 a day, $800 a month |

The page also lists lifetime credits and model-level access policies, without default values.

SoC pays for the usage. The 352 requests this test sent (both 150-question runs, the probe, and the checks run while building the provider) came to $0.786, about $0.0022 a request on average. A benchmark request carries about 5,150 prompt tokens and 126 output tokens. A full 150-question run costs about $0.34, and a day's budget covers about 36,000 such requests. The requests-a-minute limit is the one that could bind. A replay sent about 11 a minute, one at a time, so it is far from it, but an app serving several people from one key could reach it.

## The models

It serves open-weight models larger than anything on Mistral's free plan. On 18 October `/v1/models` listed `qwen3.6:35b`, `qwen3.6:27b`, `qwen3.8:27b`, `qwen3.5:9b`, `qwen3-vl:32b`, `qwen3-coder-next`, `gemma4:26b`, `llama3.1:8b`, `ornith1.0:35b`, `ornith1.5:35b` and `bge-m3`. It also listed the aliases `default`, `coder` and `coding`, and two testing models, `x-test-1` and `x-test-2`. `default` pointed at Qwen 3.6 35B, but an alias can be repointed, so the code names the model by its ID.

## Choosing the model: a two-question probe, 16 October

Before the benchmark, five SOCLAAS chat models were each given two questions, with the project's schema sent as a strict JSON schema. One question needed a growth figure computed from an Amazon FY2025 table (16.6%). The sources couldn't answer the other.

| Model | Growth figure | Abstained on the unanswerable one | Time per answer |
|---|---|---|---:|
| `qwen3.6:35b` | correct | yes | 0.7–0.8 s |
| `qwen3.8:27b` | correct | yes | 2–12 s, and 897 output tokens on the figure |
| `llama3.1:8b` | gave both years' figures, never computed the growth | yes | 1.5–3.5 s |
| `gemma4:26b` | no answer, ran out of output tokens | yes | 4–17 s |
| `qwen3.5:9b` | no answer, ran out of output tokens | no answer, ran out of output tokens | 16 s |

Two questions only rule models out. Qwen 3.6 35B went on to the benchmark, with Qwen 3.8 27B next in line if it fell short.

## What was tested

The C4 answers from the complete C0–C6 experiment (`full-matrix-20261017`, [#161](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/161)) were the baseline: `ministral-8b-2512` answering the 150 team questions over hybrid retrieval with metadata filters, top 16 passages, with no facts lookup, decomposition or refusal shortcuts. That run recorded every question's ranked passages.

The new `python -m src.evaluation.model_ablation replay` command answered those same recorded passages with Qwen 3.6 35B on SOCLAAS. It used the same `grounded_v4` prompt, the same schema and temperature 0. Only the provider and the model changed. Both sets of answers were judged by `ministral-8b-2512` with the `answer-quality-v1` rubric, the judge that scored the baseline. All 150 Qwen answers were checked to use exactly the passages the Ministral answers used.

In the tables, Ministral is G2 and Qwen is G3, the generator rows in `src/evaluation/model_ablation.py`.

## Results

| | Ministral 3 8B (Mistral) | Qwen 3.6 35B (SOCLAAS) |
|---|---:|---:|
| Judged correctness, 150 of 150 scored | 0.818 | **0.878** |
| Judged faithfulness to the cited passages | 0.916 | 0.939 |
| Citation precision against the gold passages | 0.438 | 0.561 |
| Unanswerable questions abstained (of 4) | 4 | 4 |
| Answerable questions abstained (of 146) | 1 | 1 |
| Answers with an invalid citation | 0 | 0 |
| Answers that broke the schema | 0 | 0 |
| Answers cut off at 1,024 output tokens | 0 | 0 |
| Retried after a failure, judge failures | 0, 0 | 0, 0 |
| Median / 95th-percentile generation time | 1,655 / 5,249 ms | **1,002 / 3,755 ms** |
| Mean prompt / output tokens | 5,154 / 129 | 5,153 / 126 |

The difference holds question by question. Qwen scored higher on 36, lower on 16 and the same on 98. A paired bootstrap puts the gain between +0.023 and +0.097 at 95%. A second full run early on 19 October scored 0.877, so the result is not one lucky run, though temperature 0 on a shared server doesn't repeat exactly.

By question type:

| Type | Questions | Ministral | Qwen |
|---|---:|---:|---:|
| Numeric | 88 | 0.841 | 0.903 |
| Factual | 44 | 0.817 | 0.831 |
| Temporal | 10 | 0.545 | 0.800 |
| Comparative | 4 | 0.825 | 0.912 |
| Unanswerable | 4 | 1.000 | 1.000 |

The gain comes mostly from figures and from questions across years. On factual list questions the two are close.

## Observations

**Some of Qwen's losses are the judge's.** Its largest drop, daryl-21, gave the right figure ("48% of Alphabet Inc.'s total revenues came from the United States"). The judge scored it 0 because the question said Google. Ministral's answer named no company and scored 1. The judge is a smaller model than Qwen, and how much that favours either model is unmeasured. The same judge scored every row of the complete experiment.

**Where Qwen was really worse, it was wordier.** On nicholas-01, Meta's Family of Apps products, it listed the four apps but went on to their features and "other services", and scored 0.5 against Ministral's 1.0.

**Answers can run long without being cut.** The longest Qwen answer used 887 of the 1,024 output tokens: a full list of Meta's risks that finished on its own. Six answers went past 512. The limit still fits, but it's the first thing to check for a model that writes more.

**Latency is a shared service's on a weekend.** The run went on a Sunday evening, and the repeat at midnight had a median of 1.18 s. Neither run hit a rate limit or needed a retry, over 352 SOCLAAS requests in all.

## How it differs from Mistral in practice

| | Mistral | SOCLAAS |
|---|---|---|
| Who runs it | Mistral, commercial API; tested on its free plan | NUS SoC, for teaching and experiments |
| Key | personal account and phone verification, console.mistral.ai | SoC account, SOCLAAS portal |
| Rate limits | per account: 188 requests a minute for Ministral 3 8B on the free plan, when tested | per user: 90 requests a minute, $80 a day, $800 a month; none hit in our runs |
| Cost to us | free when tested; since December 2026 Mistral charges for API usage | free; SoC pays, about $0.0022 a request here |
| Data use | the free plan used here could train on requests unless you opted out | usage is recorded for reporting, quotas and auditing; whether prompts are kept is not stated |
| Model names | versioned IDs | IDs plus aliases that can be repointed |
| How the code reaches it | `ChatMistralAI` | `ChatOpenAI`, OpenAI-compatible |

Things to know if you touch the SOCLAAS code in `src/rag/generate.py`:

- The schema goes in the request body (`extra_body`). Passed to `ChatOpenAI` as `response_format`, it makes the OpenAI client raise at the end of any answer cut at the output limit, instead of handing it on marked truncated.
- `ChatOpenAI` sends the output limit as `max_completion_tokens`, which SOCLAAS keeps to.
- SOCLAAS answers a model name it doesn't serve with HTTP 503 ("public model … is not configured"). A 503 usually means "try again", so the code reads that message and tells you to fix `LLM_MODEL` instead.
- The OpenAI client sends with `httpx2`, not `httpx`, so its connection errors are `httpx2` ones.

## Limits of this test

- One generator run each, plus one repeat of Qwen. The Ministral baseline was not repeated.
- One judge, `ministral-8b-2512`, which is smaller than Qwen and makes visible mistakes (daryl-21).
- The 150 team questions only. The 1,884 generated XBRL questions were not answered.
- Retrieval was replayed rather than run, so these times are generation alone.
- SOCLAAS's availability, and what it keeps of the prompts, weren't checked with SoC. Its limits are its published defaults, which can differ per user.

## Data

One row per question, with both models' judged correctness, abstention, generation time and output tokens:

- [`soclaas-vs-ministral-c4.csv`](https://raw.githubusercontent.com/wiki/niclow236/bt4103-team8-sec-filing-assistant/data/soclaas-vs-ministral-c4.csv)

The run summary and paired scores are also in the branch, under `docs/evaluation/generators-c4-20261018-*.json`.
