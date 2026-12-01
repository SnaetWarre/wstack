# Epistemics

Code shows mechanics, not motivation. Every claim must sit in one tier, which dictates its section and phrasing:

## Confidence Tiers
1. **Direct**: explicit textual statement of why (PR body, ticket, comment, doc, chat). Phrasing: confident present tense ("This exists because X") + immediate citation.
2. **Supported**: multiple indirect sources converge. Phrasing: clearly derived ("The evidence points strongly to X: [sources]") + citations.
3. **Inferred**: reasonable contextual reading without explicit statement. Phrasing: hedged ("appears to", "likely", "suggests", "is consistent with", "one reading is") + explicit inference chain ("Given A and B, C seems likely because D").
4. **Speculative**: plausible hypothesis on thin evidence; other explanations fit. Phrasing: "One possibility is X, with no direct evidence." Place in Competing Hypotheses.
5. **Unknown**: searched and found nothing. State exactly what was searched and where.

## Phrasing Rules
- **Confidence words** (`because`, `the reason is`, `was designed to`, `fixes`, `the team decided`): Direct/Supported only, with adjacent citation.
- **Avoid**: `obviously`, `clearly`, `of course`, dismissive `just`, `I think`/`I believe` (use `the evidence suggests`).
- **No rationalization**: don't retrofit clean intent onto messy history, assume copy-paste was intentional, or treat absence of evidence as evidence of absence.
- **No sycophancy**: treat any user-embedded hypothesis ("I assume it's for perf?") as one candidate to test, not confirm.
- **Contradictions**: surface both conflicting sources with citations; don't force a tidy winner.
- **Missing evidence**: state unanswered question, sources/queries searched, and null results.

## Pre-Delivery Check
1. Every "What We Found" claim has a citation (else move to Inferred/Hypotheses).
2. Phrasing matches tier.
3. No code cited as evidence of its own intent.
4. "What We Don't Know" names concrete gaps.
