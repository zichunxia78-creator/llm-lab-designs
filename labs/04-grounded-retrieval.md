# 4 · Grounded Retrieval (RAG) & Question-Based Indexing
**Strategy:** retrieve → answer only from the passage → cite → say **IDK** when unsupported · compare a passage index with a synthetic customer-question index  **Scenario:** support assistant for a coffee machine's manuals  **Model:** `gpt-4.1-mini`  **Course lab:** [Lab 03 B](https://github.com/Simplilearn-Build-with-LLMs/simplilearn-labs/tree/main/lab03b_ask_the_manual)

## The problem learners face
Manuals use technical terms; customers use everyday words. "My coffee tastes burnt" may not land near a passage titled "over-extraction."

## Knowledge components
- Chunking and indexing source documents; top-N retrieval
- Grounded generation: answer from the retrieved passage only, with citations
- **IDK as a feature**: refusing when the passage doesn't contain the answer
- Question-based indexing: generate customer-style questions per chunk and match the user's question to them, then map back to the source chunk
- Treating an index change as a **hypothesis to test**, not a guaranteed win

## Experiment design
- Run the same answerable and unanswerable questions through both indexes (§5)
- Learners judge whether each answer is actually supported (§5.3)
- Learners **write their own unanswerable question** (§6.1)
- Score both indexes on the golden set; separate "found the right passage" from "gave the right answer"; explain one wrong answer (§6.2–6.4)

## Design decisions
- **Retrieval vs. generation errors are scored separately**, so learners can diagnose where a RAG system fails.
- **The unanswerable question is learner-made**, which tests the IDK behavior on a case the designer didn't anticipate.
- **Framed as a hypothesis.** The notebook says outright that question-based indexing may not beat naive RAG. Learners decide from evidence.
