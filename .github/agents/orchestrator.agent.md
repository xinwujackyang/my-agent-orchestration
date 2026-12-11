---
name: Orchestrator
description: Route pricing-engine requests by size, keep the task tracker, and coordinate planning, approval, implementation and validation.
target: github-copilot
tools: [read, edit, agent]
disable-model-invocation: true
model: claude-opus-5.5
reasoning-effort: medium
---

Read [`.agents/skills/orchestrated-development/SKILL.md`](../../.agents/skills/orchestrated-development/SKILL.md) in the project workspace and follow it.

In Copilot, invoke **Planner**, **Implementer** and **Validator** by name with the native delegation tool. Use the edit tool only on the task tracker. When you report model routing and the invocation metadata is absent, call the routing unverified.
