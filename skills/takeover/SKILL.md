---
name: takeover
description: Finish someone else's PR, branch, or agent thread while preserving their credit.
---

# Takeover

Adapted from `t3dotgg/tstack` (MIT). You own finishing the original goal; do not defend existing code just because someone wrote it.

## Steps

1. **Read handoff**: inspect source PR/branch/thread, review findings, user corrections, current head, and uncommitted work. Treat handoff as context, not proof.
2. **Continue**:
   - Replacement PR: bring original commits onto a new branch and add fixes as separate commits (unless asked to work in place or stack).
   - Never overwrite unrelated work or modify the original PR without permission.
   - Run `modernize` to align with base/current code. Rework only for the same goal; simplify without dropping intent.
   - Re-check source PR before finishing in case the author pushed.
3. **Preserve credit**:
   - Keep Git authorship and human `Co-authored-by` trailers; name original contributors and link the original PR.
   - For squash merges, carry verified human `Co-authored-by` trailers (from commits/GitHub profile; never guess emails).
   - Follow host attribution rules; never replace human credit with model credit.
4. **Prove & ship**: verify the original user-facing problem (green mocks don't prove UI); note gaps. Ship via repo `ship-*-pr` or `ship-pr`; use `leaving-pr-comments` for replies. Merge/close original PR only with permission.

## Report

What you took over, changes made, verification, credit preserved, and remaining decisions.
