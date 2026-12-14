---
name: atlantis
description: Plan, apply, unlock, and troubleshoot Terraform and Terragrunt merge requests via Atlantis on GitLab. Use this skill whenever applying, re-planning, unlocking, or sequencing multi-project Atlantis MRs, handling cross-stack dependencies or mock outputs, or managing Atlantis locks, even if the user only says "apply the MR" or "run the applies."
compatibility: Requires GitLab MCP server, `glab` CLI, and `jq`.
allowed-tools: mcp__gitlab__*, Bash
---

# Atlantis

Drive Terraform/Terragrunt plans and applies on GitLab merge requests via Atlantis comments (`atlantis plan`, `atlantis apply`, `atlantis unlock`).

## Core workflow

1. **Inspect MR state first**: Check `approved`, `resolvableDiscussionsCount == resolvedDiscussionsCount` (never apply with unresolved human review comments), mergeability (not diverged), and read the latest Atlantis plan note.
2. **Verify plans before applying**: Confirm expected adds, changes, and destroys, and check whether any project's saved plan used placeholder/mock outputs.
3. **Run one command at a time**: Post a single `atlantis` comment, watch asynchronously until the Atlantis bot replies, confirm it succeeded, then post the next command.
4. **Watch asynchronously**: Use a background shell command or monitor tool that exits as soon as a new note from the Atlantis bot appears on the MR, returning control immediately and resuming on notification.
5. **Only re-plan what needs it**: Never re-plan projects whose saved plan is already valid. Only re-plan specific downstream projects (`atlantis plan -p <dependent>`) after their upstream dependency has applied and their previous plan used mock outputs. Verify real IDs replaced mocks before applying.

## Watching for Atlantis replies

Run `scripts/atlantis-wait` via a background shell command or monitor tool. Take `<atlantis_bot_username>` from the MR's prior plan note and `<posted_note_id>` from the comment you just posted:

```bash
scripts/atlantis-wait \
  --project <project_id_or_path> \
  --mr <iid> \
  --after <posted_note_id> \
  --bot <atlantis_bot_username>
```

Optional flags: `--interval <seconds>` (default `10`), `--timeout <seconds>` (default `600`). On reply, it prints `{id, author, created_at, body}` as JSON to stdout and exits `0` (`2` on API error, `3` on timeout).

## Commands

```text
# Single project (default for multi-project MRs)
atlantis plan -p <project_name>
atlantis apply -p <project_name>

# All projects in MR (only when every project has a valid, non-mock plan and no ordering dependency)
atlantis apply

# Apply without triggering Atlantis automerge
atlantis apply -p <project_name> --auto-merge-disabled

# Release locks and discard saved plans
atlantis unlock
```

Post via GitLab MCP (`save_merge_request_review` with `method: "create_note"`) or `glab mr note <iid> -m "<command>"`.

## Gotchas

- **Prefer `-p <project>` over bare `atlantis apply` on multi-project MRs**: Bare `atlantis apply` can fail with `plan file is missing` across multi-project MRs even when individual `-p` plans succeed. Step through projects one at a time with `atlantis apply -p <project>`.
- **Strict one-command-at-a-time lock**: Atlantis locks the entire MR while any `plan` or `apply` runs. Never post two `atlantis` comments back-to-back on the same MR; the second immediately errors with `pull request N is currently locked`. Wait for the bot's completion reply before posting the next command.
- **Never re-plan needlessly**: Do not run bare `atlantis plan` on a partially-applied MR or re-plan projects that already have a valid saved plan. Target only projects whose prior plan used mocks or failed (`atlantis plan -p <project>`).
- **Mock outputs silently pass plan**: Terragrunt falls back to `mock_outputs` when an upstream stack has no state yet. Never run bare `atlantis apply` on an MR containing both upstream and downstream stacks; apply the upstream first (`-p`), re-plan only the dependent (`-p`), confirm real IDs replaced mocks, then apply (`-p`).
- **All-or-nothing plan save**: If any project in a multi-project MR fails to plan, Atlantis saves none of the plans, blocking healthy projects from applying. Fix the failing project or split prerequisites into a separate MR, then re-plan.
- **Auto-merge on final apply**: Atlantis merges the MR automatically once all planned projects apply. Pass `--auto-merge-disabled` if manual steps must run before merging or applying remaining projects.
- **Cross-MR project lock**: `Plan Failed: locked` means another open MR holds the project's lock. Find the open MR holding it, coordinate with its author, and run `atlantis unlock` there.
- **Deleting a stack folder does not destroy resources**: Removing a stack directory drops the project from Atlantis's generated config, so nothing is planned or destroyed and resources stay live. Drain/destroy resources in a first MR while the folder still exists, then delete the folder in a second MR.
