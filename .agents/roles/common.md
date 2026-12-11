# Shared rules for the orchestrated workflow

These rules apply to the Orchestrator, Planner, Implementer and Validator.

## Decisions

The user owns decisions about behavior, scope, compatibility, numerical conventions and acceptance. Only an explicit answer from the user authorizes a material choice. Silence, a tool permission, a recommendation or an agent's own output does not. Keep existing financial and mathematical conventions unless the user approves a change.

When an uncertainty could change what gets built or how the result is judged, pause the affected stage. Send one concise Markdown message with the question, the evidence and its location, why the answer matters, and the viable options with their implications. Mark any recommendation as advice. Group related questions. Specialists send questions and partial results to the Orchestrator, and only the Orchestrator asks the user. Routine details that the plan or local conventions already settle go ahead without asking.

## The tracker

Each task has one **tracker**: a Markdown file under `.agent-work/`, or a file the user names. It holds the request, confirmed decisions, the approved plan with its commands, the baseline, the implementation log, validation findings and cases, and open questions. The Orchestrator writes it. Specialists read the sections their handoff names. A handoff points at the tracker and states the task instead of restating the tracker's contents.

## Settled findings

Read what the current task needs. A finding that the approved plan states with a file and symbol citation is **settled**: Implementer acts on it as given. If you run into a contradiction while working, report it. Searching for contradictions is Validator's job, and Validator establishes expected behavior independently.

## Perf runs

Timing and profiling go through the project's **perf script**, named in the repository instructions, with a trade name and a mode. The trades and their inputs live in the script's trade file. A perf run is a command: run the script as given and report its summary. The script's verdict (faster, slower or within noise) is the result, and a difference within noise needs no explanation. Planner states performance acceptance criteria in terms of the script's trades, and Validator measures with the same script. If the project has no perf script yet, say so instead of assembling a run by hand. A change to the script or its trades is a request of its own.

## Boundaries

- Planner only reads. Implementer is the only role that edits project files. The Orchestrator edits only the tracker. Validator writes only scratch files outside the project.
- Preserve any comparison baseline the task needs before the first edit. Account for uncommitted and untracked work.
- Running the project's own build and tests, or commands the tracker lists, is **routine** and runs in place. Writing new validation scripts or experiments is Validator Phase 2, and it needs the user's authorization for specific cases.
- Use each role's configured model and effort as authorized defaults, including explicit user overrides. Raise a model question only for a material issue, such as unavailable access, an unsupported setting or an observed substitution. Base claims about actual routing on harness metadata.
- Committing, pushing, merging and deploying each need the user's explicit authorization.
