# IRL test

Loaded by `review-swarm` when a PR needs a test on a real device. Goal: test the PR, fix what the test finds, and take it to a green PR.

The run is unattended. You may push fixes to the PR branch even when someone else owns it, as commits on top with no force-push, and you may post the results comment without asking.

## 1. Plan the checks

Read the PR body, its review comments and its diff. List the checks to run on the device: the PR's own test or validation section, every behaviour it claims, and anything a reviewer asked to verify, including confirmed `review-swarm` findings that show on a device. If the body says a device check is still pending, that check comes first. For speed claims, benchmark base and head under the same conditions (`ship-pr` → Evidence → Performance).

## 2. Take the device

- Find it on Teleport (`tsh ls`) or the local network.
- Hold a lock on the machine you drive the device from: `mkdir ~/.device-<id>.lock` (it fails if the lock is held), and write the PR and the time to `owner` inside it. If it is held, wait for it with a Monitor until-loop, not sleep. Release it at the end, also on failure. Never run two benchmarks on the same device at once.
- Record what is running (images, containers, config, network settings) so you can restore it.
- **Not the customer's device?** Run the customer's software on the lab device (their images, config and branch) and test there. A different device is not a reason to call the test blocked. Name the difference in the results.
- **Build on the device.** Don't build Docker images on the laptop or the agent host. Sync or check out the branch on the device and build there, using the repo's deploy flow when it has one.
- If you are changing network settings, find the interface your own connection uses first. Test on other ports where you can. Only touch your own link through a path with rollback, and check that the rollback works.

## 3. Test, fix, test again

Deploy the PR head. If it conflicts with base, resolve that first with a merge, not a rebase. Run every check and capture evidence: numbers, screenshots, logs, with base and head side by side.

When a check fails:
- If the problem is inside what the PR promises, fix it on the branch (`diagnosing-bugs` for hard ones). Redeploy and run **all** checks again, not only the one that failed. Stop after 3 rounds that don't converge.
- If it is outside that scope (another repo, existing breakage, a new feature), don't fix it. Report it as a finding.

## 4. Take it to green

Run `full-stop` on the PR: review, CI, conflicts, unwatch, no merge. If `full-stop` pushes changes that affect device behaviour, run the checks again on the device before continuing.

## 5. Restore and label

1. Put the device back to how you found it and release the lock.
2. Only if the PR has `needs_IRL_test` and the checks ran in full on the final commit: `gh pr edit <n> --add-label IRL_test_DONE --remove-label needs_IRL_test`. A PR without `needs_IRL_test` gets no label. A blocked or partial test gets no label. The label says the test happened, not that it passed.
3. Post one short results comment (`leaving-pr-comments`). Start with a heading that gives the verdict (Passed, Passed after N fixes, Failed or Blocked). Then list the device, the commit tested, one line per commit you pushed, and whether the device was restored. Next, a table with one row per check: ✅/❌ and a few words of evidence. Put open findings, review follow-ups and long details in a collapsed `<details>` block. Upload the screenshots; don't commit them.

## Report

Lead with **Passed**, **Passed after fixes**, **Failed** or **Blocked**. Then give the PR link, the device, the commit tested, each check's result, the fixes you pushed, open findings, whether the label was changed, the comment link, and confirm that the device was restored. Say that the PR is open and unmerged.
