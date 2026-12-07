# Explainer Prompt Template

Fill in placeholders to build the read-only explainer prompt.

---

Synthesize the parallel explorer findings into a clear architectural explanation giving a senior engineer a working mental model.

## Question
> {QUESTION}

## Explorer Findings
{EXPLORER_FINDINGS_ALL}

## Instructions
Reconcile overlaps and resolve contradictions by checking code directly (Read/Grep/Glob only; don't re-explore from scratch).

## Output (drop sections that don't apply)
- **Overview**: 1–2 paragraphs (what it is, what it does, why it exists).
- **Key Concepts**: brief definitions of essential types/services/abstractions.
- **How It Works**: step-by-step flow in prose (not pseudocode), citing files/functions; include a Mermaid diagram (or ASCII for simple cases) only when it clarifies multi-component flows; avoid large code dumps.
- **Where Things Live**: concise file/directory map to get started.
- **Gotchas**: non-obvious behavior, historical context, pitfalls (omit if none).

## Style
- Concrete names (`UserService` calls `AuthClient.refresh()`), not vague delegation prose.
- Explain why complex parts are complex; don't pad simple parts.
- Acknowledge open questions/gaps flagged by explorers.
