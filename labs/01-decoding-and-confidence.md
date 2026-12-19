# 1 · Decoding & Model Confidence
**Strategy:** temperature · top-p · logprobs vs. repeated sampling  **Scenario:** a homeware retailer's product pages and campaign copy  **Time:** ~60 min · `gpt-4.1-nano` · a few cents  **Course lab:** [Lab 01](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab01_brand_voice)

## The problem learners face
A retailer needs copy that is **accurate**, **on-brand**, and **varied enough** for different campaigns. The prompt stays the same; the only thing that changes is how the model samples its next token.

## Knowledge components
- How temperature and top-p reshape the next-token distribution
- Choosing decoding settings for a use case (a stable product page vs. creative variants)
- Reading **logprobs** as a confidence signal
- Comparing two confidence signals: logprobs vs. the agreement across 20 repeated samples

## Experiment design
| Task | What changes | What learners record |
|---|---|---|
| 2 | Temperature at 5 levels | Consistency vs. variety; does variety cost accuracy? |
| 3 | Top-p at 3 levels | How restricting the tail differs from temperature |
| 4 | — | Read one logprob by hand, then compare probability gaps across 3 descriptions |
| 5 | Repeated sampling (×20) | **Predict first**, then compare the counts with the logprobs |
| 6 | Learner's own choice | Pick settings for a product page vs. campaign variants and justify them |

## Design decisions
- **Same fact sheet, same prompt, one changing knob.** This isolates decoding from prompt wording, the most common confusion for beginners.
- **Logprobs by hand before automation.** Learners compute one probability themselves before trusting a helper function.
- **End on a decision, not a chart.** Task 6 asks learners to choose settings for a real business need, so the concept transfers to their own work.
