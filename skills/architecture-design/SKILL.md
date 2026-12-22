# Skill: Architecture Design

## Overview
The process of defining the structure, components, and communication patterns of the system. In the context of AI agents, this focuses on how LLMs, tools, memory, and external systems interact.

## Key Techniques (Industry Standard)
1. **System Modeling:** Use diagrams (Sequence, Component) to visualize agent-tool interactions and data flow.
2. **Modular Components:** Separate the "Brain" (LLM/reasoning) from the "Limbs" (tools/APIs) and "Memory" (RAG/Database).
3. **Strategy Patterns:** Choose the right agent pattern:
    * **ReAct (Reasoning + Acting):** For multi-step tasks.
    * **Chain-of-Thought:** For complex logic.
    * **Multi-Agent Orchestration:** For tasks requiring specialization.

## Workflow for the Agent
1. **Component Mapping:** List all external services, databases, and LLM providers required.
2. **Communication Pattern2. **Communication Pattern2. **Communication Pattern2. **Communicat RPC, or shared memory).
3. **Safety & Guardrails:** Design where validation occurs (e.g., input validation before LLM call, output validation after).
4. **Design Review:** Document the architecture and present it for verification before coding starts.
