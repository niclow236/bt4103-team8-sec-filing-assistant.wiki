# Local Qwen models: a test against Ministral

**Date:** 19 September 2026 · **Branch:** `testing-qwen`, from `main` at `43fdbf4`, no commits · **Run by:** Jarren

## Summary

- **Qwen loses to Ministral 3 14B on almost everything that matters.** It is 6 to 12 times slower, and when the passages do not hold the answer it makes a figure up instead of saying so.
- **Qwen3 4B reads figures about as well as Ministral.** When the expected figure was in the passages, it stated 11 of 12 correctly. Qwen2.5 3B managed 6 of 12, and Ministral 12 of 12.
- **Both Qwen models invent figures.** They answered 13 or 14 of the 16 figure questions whose answer was not in the passages, usually with a wrong number. Ministral declined on most of these, as the prompt asks.
- **Qwen3's thinking mode does not work with the project's settings.** It spent the whole 1,024-token output limit thinking and never wrote an answer.
- **The recommendation from the [Mistral test](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/blob/main/docs/mistral-free-tier-evaluation.md) stands:** Ministral 3 14B on Mistral's free API. Testing stopped here.

## What was tested

The 48 draft questions in `notebooks/test_data/test_questions.csv`, run through the same pipeline as the Mistral test:

1. `parse_question`
2. Hybrid retrieval, top 8
3. The `grounded_v4` prompt
4. The `GroundedAnswer` schema

The scoring was the Mistral notebook's own code, unchanged. The one difference is the model call. It was the project's own `generate()` on Ollama, with no replacement needed.

Retrieval gave the same results as in the Mistral runs:

- Right section retrieved: 44 of 48.
- Expected figure among the passages: 12 of the 28 figure questions.

So each model had the same material to work from.

| Model | Size on disk | Settings |
|---|---|---|
| `qwen2.5:3b` | 1.9 GB | Defaults, the same size as the project's `llama3.2:3b` |
| `qwen3:4b` | 2.5 GB | Thinking turned off (see below) |

Both ran on Ollama 0.34.2 on an Apple M2 MacBook with 8 GB of memory, on the GPU. 7B and larger models were not tried: at about 4.7 GB plus the 8,192-token context, they do not fit comfortably in 8 GB.

## Results

The Ministral column is from the 18 September run, not re-run for this test.

| | Qwen3 4B, no thinking | Qwen2.5 3B | Ministral 3 14B |
|---|---|---|---|
| Correct figure, when it was in the passages | **11/12**, plus half of one | 6/12 | 12/12 |
| Correct figure, all 28 figure questions (rounding allowed) | 12/28 | 6/28 | 13/28 |
| Declined to answer ("the filings do not answer this question") | 2 | 3 | 10 |
| Expected terms mentioned, list questions | 87% | 83% | 88% |
| Median time per question, end to end | 25.8 s | 14.1 s | 2.2 s |
| Slowest question | 67.7 s | 23.8 s | 6.0 s |
| Within the 30 s target | 32/48 | 48/48 | 48/48 |
| Output speed, median | 22 tokens/s | 39 tokens/s | 83 tokens/s |
| Valid answer format, none cut off | 48/48 | 48/48 | 48/48 |

The checks are the notebook's automatic ones, not hand grading.

## Observations

**Qwen2.5 3B misreads figures it was given.**

- Adobe's cost of products sold: "$218 million" (the answer is $12,115 million).
- Alphabet's US share of revenue: 46% (the answer is 48%).
- Microsoft's effective tax rate: 18% (the answer is 17.6%).
- On one question it pasted a raw table row as the answer.

**Qwen3 4B gets those same questions right.** It gave Apple's iPhone sales as $200,583 million, Broadcom's cost of products sold as $12,115 million and Alphabet's US share as 48%. The one it half missed was Salesforce: the right 93% share, but a dollar figure from the wrong year.

**Neither Qwen model says when it does not know.** On the 16 figure questions whose answer was not among the passages, Qwen2.5 answered 13 and Qwen3 answered 14, mostly with invented figures:

| Question | Qwen's answer | The filing |
|---|---|---|
| Amazon FY2025 net sales | "$12.1 billion" and "$1.2 trillion" (Qwen3) | $716,924 million |
| Oracle FY2024 total revenues | "$10,000 million" (Qwen3) | $52,961 million |
| Salesforce goodwill, FY2023 | "$7,125" (Qwen2.5), "$1,500 million" (Qwen3) | $48,568 million |
| Oracle FY2025 non-operating income | "$60 million" (Qwen2.5) | $12,443 million |

This is the weakness that matters most for this project, whose answers must come from the filings or not at all. Ministral mostly declined in the same situation.

**Qwen3's thinking has to be switched off.** Qwen3 thinks before it answers unless told not to. On a Microsoft question, it used all 1,024 output tokens (`MAX_OUTPUT_TOKENS`) thinking and returned an empty, unparseable answer after 57 seconds. With thinking off, it answered the same question correctly.

Thinking was turned off from the test script, through `ChatOllama(reasoning=False)`. The project code has no setting for it: `chat_model` in `src/rag/generate.py` would need one if Qwen3 were ever used.

**Qwen is too slow for the demo, even on this Mac.** Qwen3 missed the 30-second target on 16 of 48 questions on an M2's GPU. The team's Intel laptops run models on the CPU and will be slower still: `llama3.2:3b` took 2.3 to 3.4 minutes there.

## Limits of this test

- One machine, one run per model. Speeds on other laptops will differ.
- The checks are automatic. They count a figure as found if it appears in the answer, so they can miss a correct figure in another format and cannot judge a list answer's quality.
- Retrieval limits every model equally. Only 12 of the 28 figure questions had the figure in the passages, so the accuracy rows compare models over a small set.
- Larger Qwen models (7B and up) were not tested. They might read figures better, but on team laptops they would be slower still.

## Data

Every answer, one row per question, in the same columns as the Mistral results. The `manual_correct` column is empty, ready for hand grading:

- [`qwen2.5-3b_results.csv`](https://raw.githubusercontent.com/wiki/niclow236/bt4103-team8-sec-filing-assistant/data/qwen2.5-3b_results.csv)
- [`qwen3-4b_results.csv`](https://raw.githubusercontent.com/wiki/niclow236/bt4103-team8-sec-filing-assistant/data/qwen3-4b_results.csv)
