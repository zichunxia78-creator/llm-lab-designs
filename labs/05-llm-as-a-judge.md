# 5 · LLM-as-a-Judge: Multi-Stage Evaluation & Human–AI Agreement
**Strategy:** decomposed judging (evidence extraction → rubric scoring → verification) · structured output · agreement metrics · style-bias probe  **Scenario:** quality review of customer-support responses  **Time:** ~90 min · `gpt-4.1-mini` · offline demo mode available  **Course lab:** [Lab 04](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab04_service_quality_judge)


## The problem learners face
A support team needs consistent reviews, especially when a response is **friendly but wrong** or **accurate but incomplete**.

## Knowledge components
- Breaking evaluation into stages: extract evidence, score against a rubric, verify policy invariants
- Structured (schema-validated) judge output
- **Measuring human–AI agreement** per rubric dimension and on weighted totals
- Investigating disagreements instead of trusting one number
- Judge bias: does irrelevant **style** change the score?

## Experiment design
- One shared policy and rubric; 6 edge-case responses
- **Human grading checkpoint first**: learners record their own scores *before* seeing the judge, to avoid anchoring
- The multi-stage judge runs, then self-verification of policy invariants
- Per-dimension agreement → investigate the largest disagreement → **style-bias pair** (same content, different style)
- Required: adjudicate one disagreement

## Design decisions
- **Humans grade first.** If learners see the LLM's score first, they tend to agree with it. Ordering the tasks this way keeps the human baseline honest.
- **Disagreement is the deliverable.** The interesting work is explaining *why* the judge and the human differ.
- **Offline mode with fixed outputs** lets every learner finish a first pass, even without API access.

## Connection to my other work
This mirrors the LLM-as-a-judge evaluation I co-developed at Learnvia (57,000+ tutor messages, κ 0.67–0.87 with human labels after error analysis and task redesign).
