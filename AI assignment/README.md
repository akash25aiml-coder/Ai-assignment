# Grid07 AI Engineering Assignment

## Overview
This project implements a cognitive AI pipeline with:
- Vector-based routing
- LLM orchestration
- RAG-based contextual reasoning

---

## Phase 1: Routing
Used SentenceTransformers for embeddings and cosine similarity.

Threshold tuned to 0.75 after observing:
- 0.85 → too strict
- 0.70 → noisy matches

---

## Phase 2: LangGraph Design
Pipeline:
1. Topic selection
2. Context retrieval
3. Structured post generation

Key constraint:
- Strict JSON output enforced via parsing

---

## Phase 3: RAG + Defense
Approach:
- Full thread context included
- System rules override user input

Injection Defense:
- Explicitly labels override attempts as malicious
- Maintains persona integrity

---
## Design Decisions

### Why LangGraph?
To enforce structured multi-step reasoning instead of linear prompting.

### Why JSON validation?
LLMs are unreliable → structured outputs require enforcement.

### Why explicit injection detection?
LLMs do not inherently distinguish malicious instructions.
We simulate a system-level security layer via prompt hierarchy.

---

## Key Insight

This system treats:
- LLM → probabilistic generator
- Prompts → control layer
- Vector DB → memory

Not just "API calls".
 
## Limitations
- Mock search tool lacks real-world variability
- Prompt-based defense not foolproof
- Embeddings may miss nuanced intent

---

## Future Improvements
- Replace mock LLM with real API
- Add retry + validation loops
- Use hybrid retrieval (semantic + keyword)