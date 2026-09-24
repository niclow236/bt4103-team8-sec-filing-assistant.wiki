# Groq API free plan: a test against Ministral

**Date:** 24–25 September 2026 · **Branch:** `feature/groq-generation-test`, from `feature/final-k-sweep` at `b7b9571` ([#99](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/99), `FINAL_K` 16), discarded afterwards; this page and its data file are the record · **Run by:** Jarren

## Summary

- **Groq's free plan can't run the test, and couldn't back the app.** Each model gets 8,000 tokens a minute and 200,000 a day. At `FINAL_K` 16 a question sends about 6,000 prompt tokens, so each model can answer about one question a minute and about 30 before its daily quota runs out. The full 48 questions need about 290,000 tokens per model. No run finished.
- **The models themselves are fine.** 59 answers came back before the quota ran out. On those questions, GPT-OSS 120B and Qwen 3.8 27B stated exactly the figures Ministral 3 14B did, and missed only where retrieval hadn't found the figure. Every answer took 1.0–3.3 s end to end.
- **Groq can't stream an answer held to the schema.** Nothing shows until the whole answer arrives, about 2 s here. Ministral's first words appear after 1.4 s.
- **The recommendation stands:** Ministral 3 14B on Mistral's free API. Mistral's free plan allows 937,500 tokens a minute for that model, about 117 times Groq's.

## What was tested

The 48 draft questions in `notebooks/test_data/test_questions.csv`, run through the same pipeline as the Mistral test:

1. `parse_question`
2. Hybrid retrieval, top 16, no reranking
3. The `grounded_v4` prompt
4. The `GroundedAnswer` schema, sent as a strict JSON schema

The notebook was the Mistral notebook with the model call swapped for Groq's, through `langchain-groq`. The scoring code was unchanged. Only three Groq models held to a strict schema, and all three accepted the project's schema unchanged:

| Model | API id | Status | Used |
|---|---|---|---|
| GPT-OSS 120B | `openai/gpt-oss-120b` | production | yes, reasoning effort `low` |
| Qwen 3.8 27B | `qwen/qwen3.8-27b` | preview | yes, reasoning effort `low` |
| GPT-OSS 20B | `openai/gpt-oss-20b` | production | no, left as a spare quota |

Llama 3.1 8B and Llama 3.3 70B were enterprise-only on the free plan, and don't support a strict schema.

All three are reasoning models. Their reasoning is hidden, but it counts toward the output tokens, the time and the output limit.

## The free plan's limits

Read from Groq's rate-limit headers and error messages on 24–25 September. They're far below the figures on Groq's models page, which are for paid plans.

| Limit, per model | Groq free plan | Effect at `FINAL_K` 16 | Mistral free plan, Ministral 3 14B |
|---|---|---|---|
| Tokens a minute | 8,000, counting the prompt plus the output limit | about 1 question a minute | 937,500 |
| Requests | 1,000 a day | not the binding limit | 30 a minute |
| Tokens a day | 200,000 | about 30 questions from a full quota | none; $10 of usage a month, of which the 48-question run used about $0.02 |
| Output tokens a minute | 1,000 (Qwen 3.8 27B) | the output limit had to drop from 1,024 to 1,000 | none |

The daily quota isn't reset at midnight. It refills continuously, at about 8,300 tokens an hour. Once it is used up, each model can answer about one more question every 40 minutes. A run started just after midnight answered one question per model before stopping.

## Results

There is no full run. The one that got furthest stopped at the daily limit after 32 answers from GPT-OSS 120B (Q01–Q32) and 27 from Qwen (Q01–Q28, all but Q25). It was lost when its notebook cell timed out, because the notebook then saved only at the end. The table comes from the one line the notebook printed for each answer. Retrieval is deterministic and matched the Ministral run at 16 exactly (45/48 right sections, 22/28 figures in the passages), so the Ministral columns are its results on the same questions.

| | GPT-OSS 120B | Ministral 3 14B, same 32 | Qwen 3.8 27B | Ministral 3 14B, same 27 |
|---|---|---|---|---|
| Answers | 32 | 32 | 27 | 27 |
| Median time, end to end | 1.8 s | 2.2 s | 2.1 s | 2.2 s |
| Slowest | 2.9 s | | 3.3 s | |
| Figure stated, rounding allowed | 11/15 | 11/15 | 10/13 | 10/13 |
| Figure stated when it was in the passages | 11/11 | 11/11 | 10/10 | 10/10 |
| Expected terms mentioned, list questions | 90% | 91% | 96% | 90% |
| Hidden reasoning, median (largest) | 47 (131) tokens | none | 308 (833) tokens | none |

The checks are the notebook's automatic ones, not hand grading.

## Observations

**Accuracy matched Ministral question for question.** Both Groq models missed the same figure questions Ministral did (Q06, Q22, Q26 and, for GPT-OSS, Q30), and in each the figure wasn't in the passages. The printed lines don't say whether a model declined or gave a different figure on those, so how often the Groq models make up answers is untested.

**One list answer was much weaker.** On Q23, about the copyright risks of Alphabet's AI products, GPT-OSS 120B mentioned 10% of the expected terms, against 60% for Ministral and 100% for Qwen.

**Qwen's reasoning nearly filled the output limit.** It reasoned for up to 833 tokens, which left under 170 for the answer within the 1,000-token limit. None was cut off, but a full run might be. Qwen's reasoning effort `none` avoids this.

**The per-minute limit, not the model, set the pace.** Almost every request waited 15–55 s for the per-minute quota, and a few waited up to 166 s. Those waits were kept out of the times above, but a chatbot user would sit through them. One Qwen request (Q25) was refused outright, because its prompt plus the output limit was over the per-minute limit, so waiting couldn't help.

## Limits of this test

- No full run, and the results come from printed lines rather than saved answers.
- Only the free plan was tested. Groq's paid Developer plan lifts these limits, and would cost well under a dollar for a full run. It would still not stream an answer held to the schema.
- The checks are automatic. They count a figure as found if it appears in the answer, so they can miss a correct figure in another format and cannot judge a list answer's quality.
- One run on one day. The free plan's limits may change.

## Data

One row per printed answer, with the Ministral 3 14B score and time on the same question from its 23 September run at `FINAL_K` 16:

- [`groq-partial-run.csv`](https://raw.githubusercontent.com/wiki/niclow236/bt4103-team8-sec-filing-assistant/data/groq-partial-run.csv)
