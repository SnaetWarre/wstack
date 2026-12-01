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
- **Ready to merge.** (all merge checks pass; waiting on user), or
- **Blocked.** (blocker, what you tried, what is needed).

Include PR link, final commit, proof run, review findings + disposition, decisions made, and state plainly that the PR is open and unmerged.
