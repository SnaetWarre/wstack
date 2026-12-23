---
name: swarm
description: Investigate a question with parallel DeepSeek V4.1 Flash workers on disjoint angles, then one strong pass that checks their claims against the source, with an optional pre-scout and optional spikes. Use on "/swarm <question>", "swarm this", or "investigate with a swarm". For PR reviews use review-swarm.
---

# Swarm

Usage: `/swarm <question or task>`

Spend cheap parallel compute for breadth across **disjoint** angles, then one strong lossless pass for truth. Stages 0 and 3 are optional. **Never skip Stage 2.**

## Models

- **Workers and scouts:** always DeepSeek V4.1 Flash on `high`. Never the Fast or Free version, and never DeepSeek V4 Pro. If V4.1 Flash or `high` isn't available, or its quota runs out, say so and ask. Don't switch models silently.
- **Strong pass:** the main session's own model, in the main session.

## Launching workers

- **T3 Code:** look up the exact model id with `orchestrator_capabilities` (`search: "deepseek"`). Call `delegate_task` once per worker, all in one message, with `role: "research"`, the opencode provider, that model, and `options: { variant: "high" }`. End the turn and let completions wake you. Don't poll.
- **Code Mode with `agent()`/`llm()`:** run the stages inside one `execute` script on the same model, with `Promise.allSettled` so one failure never drops the batch. At most 16 concurrent `agent()` calls (100 total) and 32 concurrent `llm()` calls (500 total) per script.
- **Neither available:** say so and ask before using other models.

## Pipeline

### Stage 0: pre-scout (optional)

Only when you don't know what the real tracks are. Run 3-5 quick scouts to map the terrain, then write the concrete list of disjoint tracks for Stage 1.

### Stage 1: parallel workers (0-30)

Scale the count to the real unknowns. When a few files or one query settle the question, use none.

Give each worker one lens that doesn't overlap the others: prior art and postmortems, primary source and specs, correctness and edge cases, simplify or delete half, API and boundaries, adversarial or negative search, live data and economics, physical floor, hot-path performance and UX torture, or 1-2 wildcards.

Workers start with no history, so each brief holds:

- the question, and the facts already established with their source
- the worker's own lens, and what the other workers cover
- paths, commit SHAs and URLs to start from
- that it is read-only: no edits, checkouts, commits, pushes, comments, CI runs or dashboard changes
- its report path, `<scratch dir>/swarm-<topic>/worker-<name>.md`, outside the repo
- the format: numbers, `file:line` or URLs and contradictions first, measured facts kept apart from guesses, raw dumps left on disk

Never put secrets in a brief.

### Stage 2: one lossless strong pass

Wait for every worker to finish or fail. Read all raw reports in full, without summarizing or filtering them first, so contradictions stay visible. Check the high-impact claims yourself against the real files, logs or numbers. Then write the synthesis, and list any guess the answer depends on.

### Stage 3: spikes (optional)

When the synthesis rests on a guess, a risky fix or a performance claim, run another parallel batch of cheap spikes, prototypes, benchmarks or profiles against the real system. Ask first if a spike costs money, starts CI or touches something shared. If a measurement contradicts the synthesis, revise it once. Stop when nothing real turns up.

## Rules

- A worker's output is a lead. Never pass on its numbers, quotes or comparisons without checking the source yourself, even with a single worker.
- Name failed or missing workers in the report. Don't fill their gap with a guess.

## Report

Answer first, then the numbers behind it with their source, what you couldn't confirm, and how many workers ran.
