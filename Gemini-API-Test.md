# Gemini API free plan: a test against Ministral

**Date:** 24 September 2026 · **Branch:** `feature/gemini-generation-test`, from `main` at `ea61e98`, discarded afterwards; this page and its data file are the record · **Run by:** Jarren

## Summary

- **Google's Gemini API does worse than Mistral's free plan overall.** Its answers are about as accurate, but the service is too unreliable and too limited on the free plan to back the app.
- **The Gemini models can't be used on the free plan.** Each one allows 20 requests a day, and failed tries count toward that. Every Gemini Flash model tried spent long stretches refusing requests with HTTP 503 "high demand". Gemini 3.5 Flash used up its day three questions into a trial run, and Gemini 3.8 Flash answered nothing in the full run.
- **Gemma 4 26B, Google's open-weight model on the same API, was the only one to finish.** It stated every figure it answered from the passages correctly. But it failed on 6 of the 48 questions and took over 30 seconds on 4 more. Ministral 3 14B answered all 48 within 10 seconds.
- **Gemma also makes up answers more often than Ministral.** When the passages didn't hold the figure, it gave a different figure on 4 of the 9 it answered. Ministral did so on 5 of 16.
- **The recommendation from the [Mistral test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/blob/main/docs/mistral-free-tier-evaluation.md) stands:** Ministral 3 14B on Mistral's free API.

## What was tested

The 48 draft questions in `notebooks/test_data/test_questions.csv`, run through the same pipeline as the Mistral test:

1. `parse_question`
2. Hybrid retrieval, top 8, no reranking
3. The `grounded_v4` prompt
4. The `GroundedAnswer` schema, sent as Gemini's JSON schema

The notebook is the Mistral notebook with the model call swapped for Gemini's, through `langchain-google-genai`. The scoring code is unchanged. Gemini 3 and later models think before they answer, so each model ran at the lowest thinking level it accepts.

The free plan limits what could be run:

| Model | API id | What happened |
|---|---|---|
| Gemma 4 26B A4B | `gemma-4-26b-a4b-it` | Answered 42 of 48; the full results are below |
| Gemini 3.8 Flash | `gemini-3.8-flash` | HTTP 503 on all three connection tries; answered nothing |
| Gemini 3.5 Flash | `gemini-3.5-flash` | Hit the 20-a-day limit three questions into a trial run, after 12 of its tries came back 503 |
| Gemini 3.6 Flash, 3 Flash Preview | `gemini-3.6-flash`, `gemini-3-flash-preview` | Mostly 503 in spot checks; a one-word reply took 12–31 s on 3.6 Flash |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | A one-word reply took 51 s, then 200 s |
| Gemma 4 31B | `gemma-4-31b-it` | HTTP 500 in spot checks |
| Gemini 3.1 Pro | `gemini-3.1-pro-preview` | No free quota |
| Gemini 2.5 Pro, Flash, Flash-Lite | `gemini-2.5-*` | Closed to new API keys |

Retrieval has improved on `main` since the Mistral run. The expected figure was among the 8 passages for 18 of the 28 figure questions this time, against 12 then. So Gemma had more to work from than Ministral did.

## Results

The Ministral column is from the 18 September run, not re-run for this test.

| | Gemma 4 26B | Ministral 3 14B |
|---|---|---|
| Answered without an error | 42/48 | 48/48 |
| Within the 30 s target | 38/48 | 48/48 |
| Within 30 s, counting the free plan's retry waits | 32/48 | 48/48 |
| Median time per question, end to end | 3.0 s | 2.2 s |
| Slowest question | 118.9 s, plus 4 timeouts at 120 s | 6.0 s |
| Output speed, median | 47 tokens/s | 83 tokens/s |
| Correct figure, when it was in the passages | 16/18 (the other 2 got no answer) | 12/12 |
| Gave a different figure, when it wasn't in the passages | 4 of 9 answered | 5 of 16 |
| Declined to answer ("the filings do not answer this question") | 5 | 10 |
| Expected terms mentioned, list questions | 94% | 88% |
| Cut off at the token limit | 1 | 0 |

The checks are the notebook's automatic ones, not hand grading.

## Observations

**The free plan fails often.** Of Gemma's 48 questions:

- 4 timed out after 120 seconds, and 2 got HTTP 500 on all three tries.
- 4 more took 39–119 s. Three of those showed nothing until the whole answer arrived at once.
- 17 needed a retry after a 503, a 500 or a per-minute rate limit. The waits added 440 s over the run. The notebook keeps them out of the answer times, but a chatbot user would sit through them.

**Gemma's wrong figures come from the passages.** When the figure it was asked for wasn't there, Gemma sometimes answered with a nearby one:

| Question | Gemma's answer | The filing |
|---|---|---|
| Amazon FY2025 net sales | "Sales increased 12% in 2025" | $716,924 million |
| Oracle FY2022 cloud services and license support revenue | Cloud services revenue alone, $10.8 billion | $30,174 million |
| Alphabet FY2023 marketable securities | $110.9 billion of cash, cash equivalents and short-term marketable securities | $86,868 million |
| Apple FY2025 inventories | "1,400 (in millions)" | $5,718 million |

These are wrong but cited, so they're easier to catch than the invented figures from Qwen or Voxtral. Ministral declined more often in the same situation.

**One answer looped.** On Q23, about the copyright risks of Alphabet's AI products, Gemma repeated one clause until it hit the 1,024-token limit (`MAX_OUTPUT_TOKENS`). The run used temperature 0, as the project does. Google recommends leaving Gemini 3 models at their default temperature, which may be why.

## Limits of this test

- One run on one day. Gemini's 503s depend on demand at the time, so another day may go better. The 20-a-day limit won't change.
- Only Gemma finished, so the Gemini models' accuracy is untested.
- The checks are automatic. They count a figure as found if it appears in the answer, so they can miss a correct figure in another format and cannot judge a list answer's quality.
- Gemma had better retrieval than Ministral did, so the accuracy rows favour it.

## Data

Every answer, one row per question, in the Mistral results' columns plus `thinking_tokens`, `waited_s` and `busy_retries`. The `manual_correct` column is empty, ready for hand grading:

- [`gemma-4-26b_results.csv`](https://raw.githubusercontent.com/wiki/niclow236/bt4103-team8-sec-filing-assistant/data/gemma-4-26b_results.csv)
