---
name: review-swarm
description: Review a PR with parallel DeepSeek V4.1 Flash agents, verify every finding, post one GitHub review, and test on a real device when the PR needs it. Use on "/review-swarm <PR> [device]", "review swarm", or "IRL test this PR on <device>".
---

# Review swarm

Usage: `/review-swarm <PR link or number> [device] [extra instructions]`

The request covers posting the review without asking. Without an IRL test, don't push to the branch or change labels.

## 1. Read the PR

Read the body, labels, diff, and every earlier review, inline thread and comment. Fetch the PR head and base, and record both SHAs. On a re-review, list the earlier points; each one must be checked against the new head.

**IRL test?** Yes when the PR has the `needs_IRL_test` label, or the user asks for one or names a device. Otherwise only review. If it is needed and no device was given, start the reviewers first, then ask which device. Don't guess. Finish and post the review even if no answer comes.

## 2. Start the reviewers

Start 3-6 DeepSeek V4.1 Flash agents in parallel, sized to the diff. Give each its own focus, such as correctness, security and data loss, concurrency and failure handling, callers and compatibility, intent versus the PR's claims, or earlier review points.

- In T3 Code: look up the exact model id with `orchestrator_capabilities` (`search: "deepseek"`), then call `delegate_task` per reviewer with `role: "review"`, the opencode provider, that model, and `options: { variant: "high" }`. Take the regular V4.1 Flash, not its Fast or Free version.
- Never use DeepSeek V4 Pro. If V4.1 Flash or `high` isn't available, say so and ask. Don't switch models silently.

Each brief holds the repo path, both SHAs, the PR's goal, the earlier review points, the focus, and the finding format from `independent-review`. Tell reviewers they are read-only: no edits, checkouts, commits, pushes, comments or device access. They read code by SHA (`git diff <base>...<head>`, `git show <head>:<path>`, `git grep <pattern> <head>`), so the checkout can change under them.

## 3. Verify

Reviewer output is a lead, not a finding. Check each one yourself in the code or reproduce it. Merge duplicates and drop what you can't confirm, what the PR didn't cause, and what an earlier thread already settled.

## 4. Post one review

Post one GitHub review with `leaving-pr-comments`, pinned to the reviewed head SHA: a short verdict, the confirmed findings by severity as inline comments, and on a re-review which earlier points are fixed or still open. Use a `COMMENT` review unless the user asked to approve or request changes. If nothing survived, say that.

## 5. IRL test

Only when step 1 said yes: follow [references/irl-test.md](references/irl-test.md). It can start while the reviewers run, but don't push fixes until the review is posted.

## Report

PR link, review link, confirmed findings by severity, how many leads you dropped, and earlier points still open. Say whether an IRL test ran and why, and add its report.
