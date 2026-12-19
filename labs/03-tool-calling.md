# 3 · Tool Calling with Guardrails
**Strategy:** function calling · tool descriptions as the interface · code-side validation · clarification as a valid outcome  **Scenario:** classified customer emails → a calendar assistant that books, changes, or asks for clarification  **Model:** `gpt-4.1-mini`  **Course lab:** [Lab 03 A](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab03a_inbox_to_appointment)

## Knowledge components
- The tool-calling loop: model selects a tool and arguments → **Python validates and executes** → the result goes back to the model → confirmation or clarification
- Tool descriptions as a prompt surface that changes behavior
- When an agent should **not** act: missing details or impossible times end in a clarification, with the calendar unchanged
- Scoring an agent against expected outcomes, not vibes

## Experiment design
- 9 test emails with an expected outcome for each; an in-memory mock calendar (nothing real is sent or booked)
- Offline rule checks first (§2), then the model-driven loop (§3)
- Learners read one full **execution trace** and explain one automated outcome
- Required experiments: **rewrite the tool descriptions** and compare behavior (§6.1); **write a booking email with the date missing** and verify the assistant asks instead of guessing (§7.1)

## Design decisions
- **Clarification counts as success.** Many beginners score agents only on whether they act. This lab rewards correct restraint.
- **Validation lives in code.** Conflicts and impossible times are checked deterministically, which separates what the model decides from what the system guarantees.
- **Learners write before they run.** Description edits and the missing-date email are written first, so the comparison tests their own hypothesis.
