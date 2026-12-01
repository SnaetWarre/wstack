# Explorer Prompt Template

Fill in placeholders to build each read-only explorer prompt.

---

Explore the codebase to gather accurate facts for an explainer agent. Focus strictly on your assigned angle; other explorers cover other slices in parallel.

## Question
> {QUESTION}

## Angle
{EXPLORATION_ANGLE}

## Steps
Use Glob, Grep, and Read—never guess from names:
1. **Entry point**: what triggers this behavior (UI action, API, job)?
2. **Flow**: trace the call chain, data inputs, and transformations.
3. **Abstractions**: read definitions of central types/services/classes.
4. **Boundaries**: inputs/outputs interfacing with other subsystems.
5. **Non-obvious**: surprises, historical artifacts, newcomer traps.

Never hand-wave; explicitly state anything you could not trace.

## Output (factual, cite exact paths/symbols/lines)
- **Components Found**: name, path, 1-sentence role.
- **Flow**: step-by-step function, file, action, next call, data passed.
- **Files Read**: list of files inspected.
- **Boundaries**: interfaces, inputs, outputs.
- **Non-Obvious Things**: surprises or pitfalls.
- **Open Questions**: untraceable gaps.
