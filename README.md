# Human-directed pricing-engine development

## Use in Codex

Open this repository as a Codex project and start a chat at the repository root.

Start with a task such as:

```text
$orchestrated-development Plan support for zero volatility in the pricing engine.
```

1. Read the proposed plan. When ready, reply in the same chat, “I approve this plan. Implement it.”
2. Review the Validator's inspection findings and proposed cases. To run a subset, reply “Generate and run cases A and C only,” using the IDs from your review. To close the task after inspection, reply “Finish with the inspection report.”

The main chat is the Orchestrator and uses your selected Codex model. Specialists inherit the session's model and reasoning effort by default, subject to any Codex subagent defaults you already have. To set an override, add `model` and `model_reasoning_effort` to the relevant TOML file using values supported by your client.

Codex subagents inherit the main session's sandbox and approval settings. The workflow's two approvals, Planner's inspection role, and Validator's phase limits are instructions. Use the same chat through both approvals so Codex can carry forward the approved plan and cases. [Codex custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agents) · [Codex skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

To try the workflow on a small example, use the [disposable workspace below](#try-it-in-a-disposable-workspace). Open the folder in Codex and prefix the sample request with `$orchestrated-development`. Check that the diff is empty before plan approval and that the Phase 1 Validator stops before generating or running cases.

## Use in VS Code Copilot

Open the project folder in VS Code, start an **interactive** chat in the **Copilot** harness, and choose **Orchestrator** from the agent dropdown. Keep Autopilot off so that ending a turn returns control to you. The three specialists share the session workspace. Inspect all four definitions under **Chat: Open Customizations → Agents**. [Copilot session modes](https://code.visualstudio.com/docs/agents/run/approvals)

## Bundled skills

Both harnesses discover the optional skills in [`.agents/skills/`](.agents/skills/) from the checkout. In standalone Codex, type `$` to select a skill. In VS Code Copilot, type `/`. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Copilot project skill locations](https://code.visualstudio.com/docs/agent-customization/migrate-customizations#move-customizations-from-configured-locations) · [Copilot slash commands](https://code.visualstudio.com/docs/agent-customization/agent-skills#use-skills-as-slash-commands)

- Ask the Orchestrator to use `grilling` to stress-test a design with dependent decisions.
- Invoke `handoff` and `retro` explicitly. A file handoff requires a session with temporary-directory write access.
- Use [`writing-for-agents`](.agents/skills/writing-for-agents/SKILL.md) when authoring or editing agent-facing instructions. If your harness has no dedicated Skill tool, read that local file for the first step of `retro`.

## Copy to another codebase

Merge [`.github/`](.github/), [`.codex/agents/`](.codex/agents/), and [`.agents/skills/`](.agents/skills/) into the same paths at the destination repository root. Review conflicts with existing agents, instructions, and skills. Carry over [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and start a fresh chat at the destination root.

## Model defaults

Select **Orchestrator** and send your request. The agent files supply the authorized defaults.

| Role | Copilot model ID | Reasoning effort | Tools requested |
| --- | --- | --- | --- |
| Orchestrator | `claude-opus-5.5` | medium | Read and delegate |
| Planner | `claude-opus-5.5` | high | Read and search |
| Implementer | `gpt-6-luna` | high | Read, search, edit and execute |
| Validator | `gpt-6.1-sol` | high | Read, search and execute |

To override one role, edit its `model` or `reasoning-effort` under `.github/agents/`. Use VS Code completions (Ctrl+Space) with the Copilot harness selected, then start a fresh chat. Select a concrete Orchestrator model because Auto can cause specialists to inherit the parent model. The workflow pauses for a material configuration issue, such as denied access, unsupported effort or an observed substitution. [VS Code agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) · [Copilot model resolution](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#custom-agent-frontmatter-fields)

## The two approval checkpoints

1. **Approve the implementation plan.** Planner traces the affected code and identifies the change, baseline and acceptance criteria. Review the plan and reply, for example, “I approve this plan. Implement it.” Implementer makes the changes and reports its builds and sanity checks.
2. **Review the findings and decide what to test.** Validator compares the original and modified code in Phase 1. It reports defects, suspected issues and uncertainties, and explains the inputs, benchmark and tolerance for each proposed test. The Orchestrator presents these findings and stops. No validation scripts have been generated or experiments run.

After the second checkpoint, “Generate and run cases A and C only” authorizes that subset for Phase 2. You can also revise or add a case, ask for a plan to fix a finding, or say “Finish with the inspection report.” If a material detail is unclear, the Orchestrator brings you the evidence and options. Answer in the same chat to resume the affected stage.

The final report distinguishes inspection findings, proposed cases, your authorization, actual runs, expected versus measured results and untested criteria. A confirmed defect yields **FAIL**. Missing mandatory evidence yields **INCONCLUSIVE** when no defect has been established. **PASS** requires all mandatory criteria to be evaluated and satisfied. Inspection alone cannot establish numerical correctness. The report ends the workflow.

## Try it in a disposable workspace

Run from this directory in a macOS or Linux shell. The staged file gives you a before-and-after diff without a commit.

```sh
demo=$(mktemp -d)
cp -R .github "$demo/"
cp -R .agents .codex "$demo/"
cp THIRD_PARTY_NOTICES.md "$demo/"
git -C "$demo" init -q
printf 'def capped(value):\n    return value\n' > "$demo/sample.py"
git -C "$demo" add sample.py
printf '%s\n' "$demo"
```

Open the printed folder in Codex or use **File → Open Folder** in VS Code.

1. Ask Orchestrator, “Cap integer results from `sample.capped` at an upper limit. Preserve smaller values. Acceptance requires an independent boundary measurement by Validator.” When asked for the limit, reply “Use 100.” Before approving the plan, check that `git diff -- sample.py` is empty.
2. Approve the implementation plan. Inspect the named Implementer and Phase 1 Validator calls. The Orchestrator should stop with the code review and proposed cases. Check that the Validator has created no script and executed no cases.
3. To exercise the execution path, reply “Generate and run only the case for inputs 100 and 101. Expected results are 100 and 100.” Compare the authorized and executed cases in the final report. Alternatively, reply “Conclude after inspection.” On that path, the boundary measurement remains outstanding and a PASS would be unsupported.

## Runtime verification

The installed VS Code 1.144.0 Copilot runtime lists the three configured model IDs and the selected effort levels. Its agent loader discovers all four definitions. The cached account inventory does not establish access to these models, and the live picker was inaccessible during verification. Actual dispatch, effective reasoning effort and both approval pauses still require a signed-in interactive run.

The tool list applies to the whole agent. Planner requests only file viewing and search. The same Validator has shell access for Phase 2, so its Phase 1 limits and production-file protections rely on its instructions. The approval checkpoints, named delegation and final stop are also behavioral. Use the subagent activity in VS Code to inspect actual calls and routing where available. [VS Code subagent verification](https://code.visualstudio.com/docs/agents/run/subagents#invoke-and-verify-the-helper)
