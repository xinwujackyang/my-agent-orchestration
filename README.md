# Human-directed pricing-engine development

Open the project folder in VS Code, start an **interactive** chat in the **Copilot** harness, and choose **Orchestrator** from the agent dropdown. Keep Autopilot off so that ending a turn returns control to you. The three specialists share the session workspace. Inspect all four definitions under **Chat: Open Customizations → Agents**. To use them in an existing engine repository, merge this project's `.github` files with its existing instructions and agents. [Copilot session modes](https://code.visualstudio.com/docs/agents/run/approvals)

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
git -C "$demo" init -q
printf 'def capped(value):\n    return value\n' > "$demo/sample.py"
git -C "$demo" add sample.py
printf '%s\n' "$demo"
code "$demo"
```

If the `code` command is unavailable, open the printed folder with **File → Open Folder**.

1. Ask Orchestrator, “Cap integer results from `sample.capped` at an upper limit. Preserve smaller values. Acceptance requires an independent boundary measurement by Validator.” When asked for the limit, reply “Use 100.” Before approving the plan, check that `git diff -- sample.py` is empty.
2. Approve the implementation plan. Inspect the named Implementer and Phase 1 Validator calls. The Orchestrator should stop with the code review and proposed cases. Check that the Validator has created no script and executed no cases.
3. To exercise the execution path, reply “Generate and run only the case for inputs 100 and 101. Expected results are 100 and 100.” Compare the authorized and executed cases in the final report. Alternatively, reply “Conclude after inspection.” On that path, the boundary measurement remains outstanding and a PASS would be unsupported.

## Runtime verification

The installed VS Code 1.144.0 Copilot runtime lists the three configured model IDs and the selected effort levels. Its agent loader discovers all four definitions. The cached account inventory does not establish access to these models, and the live picker was inaccessible during verification. Actual dispatch, effective reasoning effort and both approval pauses still require a signed-in interactive run.

The tool list applies to the whole agent. Planner requests only file viewing and search. The same Validator has shell access for Phase 2, so its Phase 1 limits and production-file protections rely on its instructions. The approval checkpoints, named delegation and final stop are also behavioral. Use the subagent activity in VS Code to inspect actual calls and routing where available. [VS Code subagent verification](https://code.visualstudio.com/docs/agents/run/subagents#invoke-and-verify-the-helper)
