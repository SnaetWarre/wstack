---
name: deletion-principles
description: Bias every code change toward deletion and minimal diff. Apply when writing, fixing, refactoring, or reviewing code, and before adding shims, helpers, guards, or extra tests.
---

# Deletion principles

Maximize result with minimum code and complexity (combines pstack's three deletion principles).

## Project defaults

- No fallbacks, compatibility shims, thin wrappers, or "just in case" helpers unless asked.
- Removing something means removing it completely: parameter, callers, tests, and docs.
- Test real behavior; don't pile up speculative edge-case tests.

## Laziness protocol

- **Prefer deletion**: look for removals before additions.
- **Flat call hierarchy**: flatten if tracing a question crosses >3 files/layers (deep interfaces hiding real work are fine).
- **Consolidate decisions**: one source of truth; pass simple flags downstream.
- **Minimize diff**: fewer lines beat "elegant" boilerplate.
- **Question threading**: before threading a new signal through types/schemas/pipelines, look for a direct path.
- **Sweat small leaks**: remove pass-throughs, representation leaks, and duplicated choices early.
- **Test**: if a human would find it exhausting to maintain, simplify it.

## Subtract before you add

Remove complexity before building so the essential structure is visible; leave the interface the same or smaller.
- Cut before polishing; design for observed usage, not speculative edge cases.
- No unrequested validators, parsers, or guards.
- Simplify prompts; delete empty/stub references.

## Migrate callers, then delete the old API

When replacing an internal API (no external compatibility requirement), migrate all callers and delete the old API in the same change. Treat temporary adapters as timed exceptions, not architecture. Update tests to the new contract and delete tests tied only to the old implementation.
