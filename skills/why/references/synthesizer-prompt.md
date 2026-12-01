# Synthesizer Prompt Template

Fill placeholders to build the read-only synthesizer prompt.

---

Synthesize parallel investigator findings into a confidence-calibrated, cited answer following `references/epistemics.md` strictly.

## Question
> {QUESTION}

## Code Anchor
- **Files:** {FILES_WITH_LINE_RANGES}
- **Symbols:** {SYMBOLS}

## Investigator Findings
{ALL_INVESTIGATOR_FINDINGS}

## Skipped Sources
{SKIPPED_SOURCES_WITH_REASONS}

## Instructions
1. Follow `references/epistemics.md`: classify every claim as **Direct**, **Supported**, **Inferred**, **Speculative**, or **Unknown**; match phrasing to tier.
2. Reconcile overlapping findings into authoritative references; surface contradictions without picking a winner.
3. Spot-verify uncertain citations using read-only code/MCP tools (never write/modify state).
4. Test any user-embedded hypothesis independently; never cite code as evidence of its own intent; document gaps honestly.

## Output Format

### The Question
1–2 sentence restatement.

### The Code in Question
2–3 lines: paths, line ranges, key symbols.

### What We Found
- **[Direct]** {Claim}. Source: {citation}. {Quote/paraphrase.}
- **[Supported]** {Claim}. Evidence: {converging items}.

### What We Can Reasonably Infer *(omit if none)*
- **[Inferred]** {Hedged claim}. Reasoning: {evidence + inference step}.

### Competing Hypotheses *(omit if single clear answer)*
- **Hypothesis:** {1 sentence} | **For:** {items} | **Against/Missing:** {gaps/counter-signals}

### What We Don't Know
Unanswered questions, empty searches, unavailable sources, and likely human owners to ask.

### Sources Consulted
1 line per category (source control, issue tracker, long-form docs, team chat, infra observability, error tracking, analytics warehouse): what was searched, or why skipped/unavailable.

### Confidence Summary
1–2 sentences summarizing overall confidence and main gaps.

## Quality Check
Verify before returning: every "What We Found" claim has a citation; phrasing matches tier; contradictions surfaced; concrete gaps listed; user hypothesis tested; no code cited as its own intent.
