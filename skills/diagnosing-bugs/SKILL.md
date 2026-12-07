---
name: diagnosing-bugs
description: Structured diagnosis loop for hard bugs and perf regressions. Use on "diagnose"/"debug this" or broken/failing/slow reports.
---

# Diagnosing Bugs

Discipline for hard bugs; skip phases only with explicit justification. Read `GLOSSARY.md` and relevant ADRs if present.

## Redact

Replace every secret in shown commands, outputs, and artifacts with `<REDACTED>`. Use env vars for credentials; quote only signal lines from captured headers/logs. If redacted output isn't enough, ask the user.

## Phase 1: Build a tight red-capable feedback loop

Everything else consumes this signal. Do not read code to theorize before this command exists.

Construct one (roughly in order):
1. Failing unit/integration/e2e test at the bug's seam.
2. Curl/HTTP script against dev server.
3. CLI invocation with fixture diffed against known-good stdout.
4. Headless browser script (Playwright/Puppeteer, never visible) asserting DOM/console/network.
5. Replay a captured trace/payload/log through the code path in isolation.
6. Throwaway minimal harness (one service, mocked deps).
7. Property/fuzz loop (e.g., 1000 random inputs) for intermittent wrong output.
8. Bisection harness for `git bisect run`.
9. Differential loop (old vs new version or two configs).
10. HITL bash script (`scripts/hitl-loop.template.sh`) as last resort when a human must click.

**Tighten it**: make it fast (seconds, not minutes), sharp (assert exact symptom, not "didn't crash"), and deterministic (pin time, seed RNG, isolate FS/network).
**Non-deterministic bugs**: raise repro rate first (loop 100x, parallelize, add stress, narrow timing windows, inject sleeps) until debuggable.
**Blocked**: if you cannot build a loop, stop, list what you tried, and ask for environment access, a redacted artifact (HAR/logs/core/recording), or temporary prod instrumentation. Do not hypothesize without a loop.

**Done when**: one agent-runnable command already executed (show redacted command + output) that is red-capable on the user's exact symptom, deterministic (or high-rate flaky), and fast.

## Phase 2: Reproduce + minimize

Run the loop; verify it reproduces the user's exact symptom reliably and capture the exact error/output/timing.

Shrink to the smallest failing scenario by cutting inputs, callers, config, data, and steps one at a time and re-running after each cut. Done when removing any remaining element makes it pass.

## Phase 3: Hypothesize

Write **3–5 ranked, falsifiable hypotheses** before testing any:
> "If <X> is the cause, changing <Y> fixes it / changing <Z> worsens it."

Discard unfalsifiable vibes. Show the ranked list to the user before testing (don't block if AFK).

## Phase 4: Instrument

Map each probe to a Phase 3 prediction; change one variable at a time.
1. Debugger/REPL breakpoint first.
2. Targeted logs at hypothesis-separating boundaries (never "log everything and grep"). Tag every debug log with a unique prefix (e.g., `[DEBUG-a4f2]`) for single-grep cleanup.
3. **Perf**: measure baseline first (timing harness, `performance.now()`, profiler, query plan), then bisect.

## Phase 5: Fix + regression test

Write the regression test before the fix only if a **correct seam** exists (exercises the real call-site bug pattern; shallow mocks give false confidence). If no correct seam exists, document that architectural finding.

When a seam exists:
1. Turn the minimized repro into a failing test and watch it fail (if forced via mutation, diff against pristine copy to confirm).
2. Apply the fix and watch it pass.
3. Re-run the Phase 1 loop on the original un-minimized scenario.

## Phase 6: Cleanup

Verify before finishing:
- [ ] Phase 1 loop passes on original scenario
- [ ] Regression test passes (or missing seam documented)
- [ ] All `[DEBUG-...]` logs removed (`grep` confirmed)
- [ ] Throwaway harnesses deleted (or moved to a marked debug location)
- [ ] Winning hypothesis recorded in commit/PR message
