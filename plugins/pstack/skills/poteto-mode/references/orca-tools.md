# Delegate pstack work in Orca

Use this guide when the session runs inside Orca. Apply your client's Platform Adaptation guide for its other tools and settings. Load Orca's orchestration guide with `orca skills get orchestration`. If Orca sets `ORCA_CLI_COMMAND`, use that executable in the commands below.

## Choose a delegate

- Use the client's built-in subagent for search and reading. If it is unavailable, do the lookup yourself.
- Use an Orca worker for a code author, candidate, judge, or reviewer. Give each worker its assignment, the required result, and any relevant role instructions. Keep the playbook and its task list with the coordinator.
- For a judge or reviewer, include the exact commit or candidate to inspect and instruct the worker to leave the checkout untouched. Compare `git status --short` before and after the review. Apply the playbook's requirements for independence and blind judging.

## Start the work

Resolve the role using the project's or client's pstack model sheet and the skill's model defaults. Use the existing platform guide for sheet location, precedence, and syntax. Map the selected model to the Orca agent that runs it, such as `claude` or `codex`. Pass the provider model ID in `--model` and the selected reasoning effort in `--effort`. If the provider encodes effort in the model ID, pass that ID and omit the separate effort flag. Use the model and effort values supported by the selected Orca agent. Check the launch receipt for the applied options.

Use `current` for work in the coordinator's checkout. If the playbook calls for isolated work or competing edits, use `new-child` and set `--base-branch` to the required starting ref. Write a separate brief for each worker. For a parallel phase, create a Run once with `orca orchestration run-create --objective "<goal>" --json`, or reuse the Run already bound to this task. Pass its ID to each start.

```sh
orca orchestration worker-start --run "$run_id" --spec-file "$brief" \
	--worktree current --agent "$agent" --model "$model" --effort "$effort" --json
```

For a single worker, you can omit `--run`. Orca joins the bound Run or creates one. For a parallel phase, start independent workers together as described in Orca's orchestration guide. Record the Task and Dispatch IDs from each receipt.

## Collect results

End your turn after dispatch. Orca wakes the coordinator when a worker sends `worker_done`. Wait for every worker in the phase to settle before starting work that depends on their results. Read the reported result before advancing. A successful Task can contain a negative review verdict.

If you need details beyond the report, use `orca orchestration worker-read --dispatch <dispatch_id> --source transcript`. Follow Orca's recovery instructions for a failed start or a stopped worker. Use Orca's wake messages to resume the playbook.

See the [source and license notice](licenses/NOTICE-pstack-orca.md) for this guide.
