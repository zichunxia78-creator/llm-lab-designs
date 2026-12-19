# 6 · Agents, Memory & Collaboration
**Strategy:** rolling-summary memory · constraint/preference separation · persona panel + third-agent synthesis · deterministic validation · ReAct, Reflexion, debate, Mixture-of-Agents  **Scenario:** a travel assistant that forgets preferences and gives one-sided advice  **Time:** 180–210 min across two sessions · `gpt-4.1-mini` · capped live calls  **Course lab:** [Lab 05](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab05_tripwise_panel)

## Knowledge components
- **Explicit memory**: a rolling summary across turns that separates hard constraints, soft preferences, and unresolved questions
- **Memory replacement, not accumulation**: when needs change, superseded preferences must be overwritten
- **Persona panel**: a Budget Steward and an Experience Curator answer the same grounded question; a third agent synthesizes **without hiding the trade-offs**
- **Code validates the plan**: budget, time, and walking limits are checked deterministically
- Session 2 recovery patterns: working vs. episodic memory, ReAct-style loops with feedback, Reflexion-style retries, two-round debate, layered Mixture-of-Agents, failure diagnosis against a published benchmark (TravelPlanner), and a framework survey

## Experiment design
- Session 1 builds the system: memory contract → six-turn memory updates → **memory audit** → panel → synthesis → validation → changing needs
- Required experiment: **expose lost preferences**
- Session 2 makes it recover: each numbered activity adds one recovery strategy and compares it with the baseline
- Every result must be labeled as fixture, live, recorded, or simulated

## Design decisions
- **Transparent orchestration.** The notebook states plainly that personas are a design pattern, not independent minds, which avoids a common misconception.
- **The memory audit is a checkpoint.** Learners check what the agent "remembers" against what the traveler actually said before moving on.
- **Provenance labels on every result** teach a habit most agent demos skip: knowing whether an output came from a live model.
