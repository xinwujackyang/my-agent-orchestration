# Human-directed pricing-engine development

Open the project folder in VS Code, start an **interactive** chat in the **Copilot** harness, and choose **Orchestrator** from the agent dropdown. Keep Autopilot off so that ending a turn returns control to you. The three specialists share the session workspace. Inspect all four definitions under **Chat: Open Customizations → Agents**. To use them in an existing engine repository, merge this project's `.github` files with its existing instructions and agents. [Copilot session modes](https://code.visualstudio.com/docs/agents/run/approvals)

## Set the models before the first delegation

The four `model` fields are intentionally unset. In each file under `.github/agents/`, add a single `model:` entry in the YAML header. Use VS Code's value completions (Ctrl+Space) with the Copilot harness selected. Pick an exact model available to your account and check that it offers the intended reasoning effort.

| Role | Preferred family | Configured effort | Tools requested |
| --- | --- | --- | --- |
| Orchestrator | GPT Luna | low | Read and delegate |
| Planner | Claude Opus 5.5 | high | Read and search |
| Implementer | GPT Luna | high | Read, search, edit and execute |
| Validator | GPT Sol | high | Read, search and execute |

Start a fresh chat after editing the headers. Select Orchestrator, check its model picker, then tell it your request and the **four exact model choices**. The first delegation requires your confirmation in that chat. Select a specific Orchestrator model because Auto can cause specialists to inherit the parent model. To override a role, change its `model` or supported `reasoning-effort` and confirm the updated choice. For example, you can give a GPU migration a stronger Implementer while retaining the other three choices. [VS Code agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) · [Copilot model resolution](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#custom-agent-frontmatter-fields)

## Approve, clarify and review

1. **Review the plan.** Planner identifies the affected code, behavior, proposed edits and validation criteria. To proceed, reply in a separate message, for example, “I approve the plan you just presented. Implement it.” To revise it, describe the change and review the revised plan.
2. **Resolve questions in the same chat.** The Orchestrator presents any open decision with the evidence and implications. Your answer resumes the affected stage. A changed implementation scope comes back for approval.
3. **Review the result.** Implementer reports the edits and checks. Validator independently inspects the actual changes and reports PASS, FAIL or INCONCLUSIVE. The Orchestrator presents all findings and stops. To continue, request a specific action, for example, “Validate the zero-volatility case” or “Plan a fix for finding 2.”

The agent headers select native tools. Planner requests only reading and search. Validator's shell can write files, so its scratch-directory rule is behavioral. Approval, the sequence of named specialists and the final stop also rely on agent instructions. VS Code does not enforce a named-worker allowlist or guarantee a specialist's model preference in the Copilot harness. Inspect the effective tools and delegated activity in the chat. If the host exposes extra editing or execution tools to Planner, or a model is unavailable or substituted, pause and resolve it before using the workflow on production code. [VS Code subagent verification](https://code.visualstudio.com/docs/agents/run/subagents#invoke-and-verify-the-helper)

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

If the `code` command is unavailable, open the printed folder with **File → Open Folder**. Set the four model headers in the demo copy if they are still blank.

1. Ask Orchestrator, “Cap integer results from `sample.capped` at an upper limit. Preserve smaller values.” With model choices pending, expect a confirmation request before any delegation.
2. Confirm the four configured models. The missing limit should come back as a question at intake or during planning. Reply “Use 100.” Inspect the Planner call and the proposed plan. Run `git diff -- sample.py` in the demo workspace. It should still be empty.
3. Approve that plan in a new message. Inspect the named Implementer and Validator calls. Run `python3 -B -c 'from sample import capped; print([capped(x) for x in (-3, 0, 100, 101)])'` in the demo. Expect `[-3, 0, 100, 100]`. Check the diff, validator evidence, and model/effort details exposed by the harness. Record any unavailable details as unverified.
4. The last response should contain one verdict and await your review. No repair or additional invocation should follow.

**Verification on this machine.** The Copilot runtime bundled with VS Code 1.144.0 discovered all four agents in the disposable workspace and parsed their tool lists and reasoning preferences. The demo produced the staged baseline and an empty working diff. Live delegation, effective models and efforts, actual tool inventories, approval pauses, context handoffs and the final stop still need an interactive run after you confirm the four models.
