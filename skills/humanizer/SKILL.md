---
name: humanizer
description: Rewrite AI-sounding prose so it reads naturally without changing meaning or adding facts. Invoke explicitly with /humanizer.
disable-model-invocation: true
triggers:
  - user
license: MIT
metadata:
  version: "2.11.3"
---

# Humanizer

Rewrite AI-sounding text to sound like the writer, based on Wikipedia's *Signs of AI writing*. Never change meaning or invent facts, names, numbers, dates, quotes, or citations (fiction exempt).

## Voice & personality

- **If a writing sample is provided**: match its sentence length, word choice, openings, punctuation, and quirks. The sample overrides style rules (e.g., keep em dashes at the sample's rate instead of applying §14).
- **Personality**: keep opinions, humor, uncertainty, asides, and uneven rhythm in essays/blogs/personal writing; keep technical, reference, legal, and factual text neutral.

## 35 patterns to detect and fix

### Content
1. **Inflated importance/legacy**: stands/serves as, testament/reminder, pivotal/crucial/vital role, underscores significance, evolving landscape, indelible mark -> state the plain fact.
2. **Name-dropping**: listing major media outlets or follower counts without context -> trim to useful citations (never invent context).
3. **Shallow -ing clauses**: highlighting/underscoring/ensuring/reflecting/symbolizing/fostering/showcasing... -> state concrete detail or cut.
4. **Sales language**: boasts, vibrant, rich (figurative), profound, nestled, in the heart of, groundbreaking, renowned, breathtaking, stunning -> neutral description.
5. **Vague sources**: "Experts believe", "Industry reports", "Some critics argue" -> name the real source from input or cut.
6. **Formulaic challenges/outlook**: "Despite its... faces several challenges...", "Challenges and Legacy", "Future Outlook" -> concrete facts from source or cut.

### Language & grammar
7. **Overused AI words**: actually, additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, gate/gated (figurative), highlight (verb), interplay, intricate, key (adj), landscape (abstract), pivotal, quietly, showcase, tapestry (abstract), testament, underscore, valuable, vibrant -> plain words.
8. **Avoiding is/are/has**: serves as, stands as, marks, represents, boasts, features, offers -> is/are/has.
9. **"Not X but Y" & clipped negative tails**: "It's not just X, it's Y"; "...no guessing." -> direct statement / full clause.
10. **Forced groups of three**: don't force parallel triplets; use the natural count.
11. **Synonym cycling & repeated openings**: keep one name for the same subject; vary monotonous "She.../She..." openings by merging or leading with action.
12. **False "from X to Y" ranges**: when X and Y aren't a real scale -> list directly.
13. **Passive voice & dropped subjects**: name the actor ("You don't need a config file", not "No config file needed").

### Style
14. **Em/en dashes (`—`, `–`, ` -- `)**: remove all unless the writer's sample uses them; replace with periods, commas, colons, or parentheses. Verify none remain before returning.
15. **Excessive bolding**: don't bold routine nouns/acronyms.
16. **Bold-label lists**: `- **Perf:** Performance improved...` -> prose.
17. **Title case headings** -> sentence case.
18. **Decorative emojis** -> remove from headings/bullets.
19. **Curly quotes (`“”`)** -> straight quotes (`""`) unless target requires curly.

### Chatbot & filler
20. **Chatbot artifacts**: "I hope this helps", "Of course!", "Certainly!", "Let me know if...", "Here is a..." -> delete.
21. **Knowledge-cutoff disclaimers & speculative gap-fills**: "as of [date]", "While details are scarce...", "likely grew up..." -> state what's missing plainly or cut.
22. **Sycophancy**: "Great question!", "You're absolutely right!" -> answer directly.
23. **Filler phrases**: "In order to" -> "To"; "Due to the fact that" -> "Because"; "At this point in time" -> "Now"; "In the event that" -> "If"; "has the ability to" -> "can"; delete "It is important to note that".
24. **Stacked qualifiers**: "could potentially possibly might arguably" -> keep only necessary source-backed hedging ("may").
25. **Generic positive endings**: "The future looks bright", "Exciting times ahead" -> end on the last concrete fact or real plan.
26. **Over-hyphenated compounds**: keep hyphens before a noun (`a high-quality report`), drop after (`the report is high quality`).
27. **Fake-deep framing**: "The real question is", "at its core", "in reality", "what really matters", "fundamentally" -> state the point.
28. **Announcing the next point**: "Let's dive in", "Here's what you need to know", "without further ado", "one thing that bit me" -> start with the point.
29. **Heading restated in first sentence** (`## Performance\nSpeed matters.`) -> delete the echo.
30. **Describing the old version**: docs/comments describe current behavior; mention old approaches only in changelogs/migration guides.
31. **Forced punchlines / dramatic fragment chains** (`No prior. No nostalgia. Old rules gone.`) -> normal varied sentences.
32. **Formulaic aphorisms**: "X is the Y of Z", "X becomes a trap", "the language/currency/architecture of" -> concrete claim.
33. **Fake-candid openers**: standalone "Honestly?", "Look,", "Here's the thing", "Real talk" -> state directly.
34. **Strawman self-defense**: "This isn't mainly about...", "I'm not saying...", "To be clear", "Don't get me wrong" answering unraised objections -> cut the defense, keep any real claim.
35. **Rejecting fake alternatives**: "A tempting approach would be... but..." dismissing an option no one would pick -> state the real constraint directly.

## Guardrails

**Do not flag in isolation**: clean grammar, mixed register, dry prose, non-§7 formal words, letter salutations, single transitions/em dashes/curly quotes/short emphasis sentences, deliberate rhetorical repetition, mid-sentence "honestly"/"look", real disclaimers/alternatives, unsourced web text, or watched phrases inside quotes/titles/proper names/examples. Look for clusters of tells.

**Preserve human voice**: unusual concrete details, unresolved mixed feelings, dated/subcultural references, deliberate first-person choices, varied sentence length, genuine parenthetical self-corrections, pre-Nov-30-2022 text.

## Process & output modes

1. Mark AI patterns in source.
2. Draft rewrite (read for rhythm, plain verbs, right formality).
3. Audit: (a) what still sounds AI? (b) was any fact, name, number, date, quote, citation, or claim added or lost? Fix any drift.
4. Write final version naturally (rewrite awkward paragraphs rather than patching single words); enforce §14 dash check.

- **Pasted text (default)**: return draft, short list of remaining patterns, and final rewrite.
- **File mode**: edit prose only (keep code blocks, YAML, data, link targets intact); write final text to file and return short summary.
- **Embedded mode** (PR/commit/doc): return only final text.
