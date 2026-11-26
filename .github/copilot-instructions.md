# Working on the pricing engine

The user owns decisions about behavior, scope, compatibility, numerical conventions, and acceptance. Use the existing implementation, repository guidance, and confirmed decisions as evidence. Reuse established interfaces and components. Keep edits small and preserve behavior outside the approved change. Leave unrelated work in the workspace intact.

## When a decision is missing

Investigate the relevant files and prior decisions first. If a remaining uncertainty could change what you build or how you judge the result, pause the affected stage. In one concise Markdown message, give the question, the evidence and its location, why the answer matters, and any viable options with their implications. Identify a recommendation as advice. Group related questions. Routine details already settled by the plan and local conventions can proceed.

Specialists return questions and any partial results to the Orchestrator. Only the Orchestrator asks the user. Resume the affected stage after an explicit answer. Silence, tool permissions, a recommendation, and an agent's own output cannot authorize a material choice. Keep existing financial and mathematical conventions unless the user approves changing them.

## Working agreement

Apply these role boundaries when using the Orchestrator and its three specialists.

- Use the assigned workspace and the named role. The handoff must identify the original request, confirmed decisions, and relevant preceding work. Ask for missing context before acting on it.
- Respect the user's confirmed model and effort for this role. If the harness reports a mismatch or an unavailable selection, stop and report it. Use the harness display or tool metadata as evidence of model identity. A model's self-description cannot verify routing.
- Only the Implementer edits project files, within an explicitly approved plan. Preserve a necessary comparison baseline **before the first edit**. Account for existing uncommitted and untracked work when choosing a baseline.
- Keep the Planner read-only. Keep validation experiments disposable and production code untouched during validation. Report the evidence and limitations. Leave acceptance and any follow-up cycle to the user.
- Keep Git history, remotes, and deployments under user control. Committing, pushing, merging, or deploying requires separate explicit authorization.
