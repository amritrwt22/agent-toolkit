# Skill: Requirements Discovery

## Overview
The practice of converting high-level, often ambiguous, "vibe-based" requirements into technical specifications that can be handed to an LLM agent to execute.

## Key Techniques (Industry Standard)
1. **User Story Mapping:** Map out the user journey. Don't just list features; list the *problems* the user is trying to solve.
2. **The "5 Whys" for AI:** When a user asks for an AI feature, ask "Why?" five times to get to the underlying business driver, which prevents over-engineering and hallucination-prone features.
3. **Constraint Enumeration:** Explicitly list:
    * **Latency:** (e.g., synchronous response vs. async background task).
    * **Data Grounding:** (e.g., can the model use internal knowledge, or must it only use retrieved context?).
    * **Accuracy Thresholds:** (e.g., what is the failure condition for the agent?).

## Workflow for the Agent
1. **Ambiguity Check:** Before writing a single line of code, the agent must output a "Clarification List" if any requirement is subjective (e.g., "fast," "simple," "user-friendly").
2. **Success Criteria Definition:** Every task must be paired with a "Done" checklist (e.g., "The agent creates a summary, and the summary passes this JSON schema validation").
3. **PRD Generation:** The agent must synthesize these into a Product Requirements Document (PRD) before moving to *Architecture Design*.
