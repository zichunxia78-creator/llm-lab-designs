# 2 · In-Context Learning: Demonstration Selection & Worked Reasoning
**Strategy:** zero-shot → convenience few-shot → selected few-shot → worked reasoning (chain-of-thought)  **Scenario:** a retailer's returns policy applied to tricky tickets (delivery dates, item condition, missing receipts)  **Time:** one class session plus a background eval run · `gpt-4.1-mini` · under $1  **Course lab:** [Lab 02](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab02_returns_icl)

## Knowledge components
- A zero-shot baseline for a policy-classification task
- **Demonstration selection:** label coverage and decision-boundary coverage, not "the first few examples"
- Worked reasoning in demonstrations (chain-of-thought) and when it helps
- Evaluation beyond accuracy: per-label precision/recall/F1, run-to-run stability, **token cost**

## Experiment design: one controlled experiment, four conditions
| Condition | Prompt contents |
|---|---|
| A. Zero-shot | policy + ticket |
| B. Convenience few-shot | policy + the first *k* examples + ticket |
| C. Selected few-shot | policy + *k* examples the learner picks to cover decision boundaries + ticket |
| D. Worked reasoning | C's examples with their policy checks written out; the model writes its checks before deciding |

All few-shot conditions use **k = 4**, so the number of examples is not a confound.

## Design decisions
- **B vs. C is the core lesson.** "Few-shot helps" is only half true; *which* shots matter. Making learners choose, and then compare their pick with the convenient one, makes that visible.
- **Practitioner discipline built in.** Debug on 2 dev tickets, then the full dev set; run the eval set **once** after prompts are final; save every run with a timestamp.
- **Cost as an outcome.** Worked reasoning often costs more tokens. Learners weigh accuracy gains against token cost, as a PM would.
- **Error analysis to finish.** Learners explain one error in terms of the policy and the course concepts.
