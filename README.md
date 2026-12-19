# Designing Hands-on LLM Labs for Working Professionals

**Zichun (Orey) Xia** · Learning designer & TA, *Building with LLMs* (Simplilearn × Prof. Travis Breaux, CMU) · Nov 2026 – present

I design the hands-on Python labs for a live course that teaches 100+ working professionals (about half from JPMorgan) to build with large language models. Each lab turns one **knowledge component** of LLM engineering into a 60–210 minute guided experiment that learners run in Jupyter against a real model.

This repo explains what each lab teaches, how it is structured, and why. The student notebooks are Simplilearn course materials and live in the course's public repo:
→ [Simplilearn-Build-with-LLMs/simplilearn-labs](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs)

---

## The labs at a glance

| # | Knowledge component | Prompting / system strategy | Scenario | Course lab |
|---|---|---|---|---|
| 1 | [Decoding & model confidence](labs/01-decoding-and-confidence.md) | Temperature, top-p, logprobs vs. repeated sampling | Brand-voice product copy | Lab 01 |
| 2 | [In-context learning](labs/02-in-context-learning.md) | Zero-shot → convenience few-shot → *selected* few-shot → worked reasoning (CoT) | Retail returns policy | Lab 02 |
| 3 | [Tool calling with guardrails](labs/03-tool-calling.md) | Function calling, tool descriptions, code-side validation, clarification as an outcome | Email → calendar booking | Lab 03 A |
| 4 | [Grounded retrieval](labs/04-grounded-retrieval.md) | RAG with citations + IDK; question-based (synthetic query) indexing | Product-manual support | Lab 03 B |
| 5 | [LLM-as-a-judge](labs/05-llm-as-a-judge.md) | Multi-stage judging (evidence → rubric → verification), human–AI agreement, style-bias test | Support quality review | Lab 04 |
| 6 | [Agents, memory & collaboration](labs/06-agents-memory-collaboration.md) | Rolling-summary memory, persona panel + synthesis, ReAct, Reflexion, debate, Mixture-of-Agents | Travel planning assistant | Lab 05 |

Labs 06–08 of the course are in progress.

---

## Design principles across the labs

These come from my training in learning science (CMU METALS) and show up in every lab.

1. **One controlled variable per experiment.** Each lab fixes the model, data and settings and changes one thing: temperature, the choice of demonstrations, the tool descriptions, the index. Learners see cause and effect instead of noise. In Lab 2, every few-shot condition uses the same *k = 4*, so the number of examples isn't a confound.
2. **Predict, then observe.** Learners write down a prediction before running the cell (Lab 1 §5.1, Lab 3 §6.1, Lab 5's human grading before seeing the judge). A visible gap between prediction and result is where learning happens.
3. **Evaluate like a practitioner.** Every lab ends in measurement, not "it looks good": per-label F1 and run-to-run stability (Lab 2), outcome tables against expected actions (Lab 3), IDK-correctness on unanswerable questions (Lab 4), human–AI agreement (Lab 5), and deterministic budget checks (Lab 6). Each lab also keeps a dev/eval split and the rule "don't tune on the eval set."
4. **Failure is part of the design.** Each lab has a required experiment that breaks the system on purpose: a missing-date email, a learner-written unanswerable question, a style-only change to fool the judge, lost preferences in memory.
5. **Code, not the model, enforces the rules.** Calendar conflicts, policy invariants, and budget and walking limits are checked in Python, so learners see where an LLM should and shouldn't be trusted.
6. **Low cost, low friction for working adults.** Small models (`gpt-4.1-nano` / `-mini`), whole-lab costs of cents to under $1, and an **offline demo mode** with recorded outputs so learners can finish a first pass without an API key. One `START_HERE` notebook handles setup and syncs fixes in class without overwriting learners' work.

---

## My role

- Designed the lab sequence, the scenarios, datasets and experiments, and the learning objectives for each lab.
- Co-designing the capstone assessment rubric with Prof. Travis Breaux: measurable success criteria and human-oversight requirements for learners' AI agents.
- TA for the live sessions.

*Course materials © Simplilearn. This repo contains my own design write-ups only.*
