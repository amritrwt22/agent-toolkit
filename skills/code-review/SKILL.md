# Skill: Code Review

## Overview
The process of ensuring code quality, security, and maintainability. For AI agents, this includes reviewing both the application code and the "agent code" (prompts, tool definitions).

## Key Techniques
1. **Static Analysis:** Use linters and type checkers (e.g., Pylint, MyPy) to find low-hanging fruit.
2. **Semantic Review:**
   - **Logic:** Does the code solve the problem?
   - **Prompt Quality:** Are instructions clear? Could they be more efficient (e.g., fewer tokens)?
   - **Security:** Are secrets properly handled? Are external calls sanitized?
3. **Collaborative Feedback:** Provide actionable, constructive feedback to human collaborators.

## Workflow for the Agent
1. **Pre-Review:** Run automated checks first.
2. **Review:** Inspect the code/prompt changes against the PRD.
3. **Summarize:** Provide a high-level summary of findings and a checklist of changes for the human reviewer.
