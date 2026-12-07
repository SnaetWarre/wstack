---
name: full-stop
description: Same as full-send, but stop at a green PR for the user to merge. Use when the user says "full stop".
---

# Full stop

Follow `full-send` in `full-stop` mode, with these overrides:

- Never merge, enable auto-merge, push to base, or ask another agent to merge. If auto-merge is on, disable it and report it.
- Stop when all merge checks pass; leave PR open.
- In T3 Code, call `unwatch_pull_request` before stopping or asking.

## Report

Lead with:
- **Ready to merge.** Every merge check passes and the PR waits for the user.
- **Blocked.** Say what stops it, what you tried, and what is needed.

Then the PR link (and the ClickUp ticket link when there is one, with whether you posted the PR there), the final commit, how you proved the change, review findings and what you did with them, and each decision you made. Say plainly that the PR is still open and unmerged.

