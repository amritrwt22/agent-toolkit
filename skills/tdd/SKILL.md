# Skill: Test-Driven Development (TDD)

## Overview
A software development process where tests are written *before* the code. For AI agents, this is critical to ensure reliability and prevent regressions as the agent's behavior evolves.

## Key Techniques
1. **Red-Green-Refactor:**
   - **Red:** Write a failing test for a small piece of functionality.
   - **Green:** Write the minimal code to pass the test.
   - **Refactor:** Clean up the code while ensuring tests remain passing.
2. **Unit Testing:** Isolate logic (e.g., parsing a specific response, formatting a tool input).
3. **Integration Testing:** Test how the agent interacts with external systems (e.g., mock API calls, mock database responses).
4. **Property-Based Testing:** Define properties that should always hold true (e.g., "the output must always be a valid JSON"), regardless of input.

## Workflow for the Agent
1. **Test Strategy:** B1. **Test Strategy:** B1. **Test Strategy:** B1. **Test Strategy:**:** Coding is driven by satisfying the test suite.
3. **Continuous Verification:** Every change triggers the test suite to ensure the "intelligence" hasn't regressed.
