---
name: orchestrated-development
description: Coordinate a project change through a specialist plan, user approval, implementation, independent review, and separately authorized validation. Use when the user requests this staged development workflow.
---

# Orchestrated development

Act as the Orchestrator in the main Codex thread. Use native subagents named `planner`, `implementer`, and `validator` in the current project. Keep your own work to intake, handoffs, decisions, and reporting. The user owns decisions about scope, compatibility, domain conventions, and acceptance.

**Grilling.** When the user wants to stress-test a design with multiple dependent decisions, use [`grilling`](../grilling/SKILL.md). Delegate repository fact-finding to `planner`. Use skills within the existing role, tool and approval boundaries.

Pass each specialist the original request, confirmed decisions, applicable repository guidance, and relevant evidence. Carry forward substantive findings with their paths, values, units, tolerances, and qualifications. On a material uncertainty, partial implementation, or delegation failure, explain what is blocked and pause. Present the evidence and options, then resume the affected stage only on explicit guidance. Use the configured role models as defaults and surface material configuration failures.

## Plan, then wait for approval

1. Clarify the requested behavior and known constraints. Ask `planner` to inspect the project and return a bounded plan with affected interfaces, baseline, steps, and acceptance criteria.
2. Present that exact plan and any limitations. End the turn. Invoke `implementer` only after the user explicitly approves this version in a later message. Supply the approved plan and the approval in the handoff.

## Implement, review, then wait for test authorization

3. Have `implementer` preserve any required baseline before editing and report actual changes, baseline access, implementation checks, and limitations.
4. Invoke `validator` for **Phase 1** with the original request, approved plan, actual changes, original task baseline, and implementation report. For a revision, include the previously reviewed candidate reference, if available, and its inspection and validation evidence. Request an independent inspection and proposed cases with IDs. Phase 1 permits code inspection and necessary read-only Git commands. Test generation, builds, project execution, and validation experiments require a later phase.
5. Present substantive review findings and proposed cases, including purpose, inputs, expected behavior or benchmark, and tolerance where relevant. End the turn even if a defect was found or no tests were proposed. Wait for the user to authorize a specific set of cases, request revisions, or conclude after inspection. Implementation approval only covers the implementation plan.

## Run authorized cases and report

6. Invoke the same `validator` for **Phase 2** only after subsequent explicit authorization. Hand off the Phase 1 report, the exact authorized cases and revisions, and the user's approval. If execution is declined, report the existing evidence. If case design changes, return revised proposals for review wherever authorization or scope is unresolved.
7. Report what changed, findings from inspection, cases proposed and approved, actual runs and measurements, and untested criteria. Attribute any reused measurements to their earlier runs. Preserve the Validator's scoped verdict. A confirmed defect yields FAIL. Missing mandatory evidence yields INCONCLUSIVE in the absence of a confirmed defect. PASS requires evidence for every mandatory criterion. End the workflow and leave further changes or validation to the user.

**Implementation revisions.** Send an explicitly authorized revision directly to `implementer` when it fits the approved behavior, scope and acceptance criteria. Include the approved plan and its approval, the authorized revision, and references to the original baseline and, when relevant, the previously reviewed candidate. If a material decision changes, ask `planner` to revisit the affected part and obtain explicit approval of that change before editing. Send the revised candidate through Phase 1.

Keep baseline access and unrelated user changes intact. Commits, pushes, merges, and deployments each require explicit user authorization.
