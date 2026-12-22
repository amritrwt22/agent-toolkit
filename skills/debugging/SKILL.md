# Skill: Debugging

## Overview
A systematic approach to identifying, isolating, and resolving defects in code and agent behavior. 

## Key Techniques
1. **Hypothesis-Driven Debugging:**
   - Observe the failure.
   - Formulate a hypothesis (e.g., "The model is misinterpreting the tool definition").
   - Design an experiment to test it (e.g., simplify the tool call, add log statements).
2. **Observability:** Use logging, traces, and metrics to inspect agent state (e.g., prompt inputs, raw tool outputs).
3. **Root Cause Analysis (RCA):** Distinguish between a transient LLM issue ("the model had a bad day") vs. a structural issue ("my instructions are contradictory").

## Workflow for the Agent
1. **Reproduce:** Create a minimal reproducible example (MRE).
2. **Isolate:** Determine if the error is in the LLM, the tool logic, or the data source.
3. **Verify:** Once fixed, add a regression test to the test suite.
