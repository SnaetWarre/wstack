---
name: unslop
description: Strip AI writing patterns from all user-facing prose (chat replies, PRs, commits, docs, emails, UI copy). Load before first reply or run /unslop.
---

# Unslop

Scan for the patterns below and rewrite preserving meaning and tone. Rule numbers are stable IDs cited by other skills (gaps are intentional).

## Patterns

### Content
3. **Superficial -ing phrases**: "highlighting...", "ensuring...", "reflecting...", "showcasing...", "fostering..." -> cut or cite real sources.
5. **Vague attributions**: "Experts believe", "Industry reports suggest" -> name source or cut.

### Language
7. **AI vocabulary**: additionally, crucial, delve, enduring, enhance, fostering, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore, vibrant -> plain words.
8. **Fancy "is"/"has"**: "serves as", "stands as", "boasts", "features" -> "is"/"has".
9. **"Not just X, but Y"** -> state the point directly.
10. **Rule of three**: don't force ideas into threes; use the natural count.
11. **Synonym cycling**: pick one term and repeat it instead of rotating synonyms.
12. **False ranges**: "from X to Y" without a real scale -> list directly.

### Style
13. **Em dashes**: avoid entirely; use periods or commas (no parentheses, en dashes, or hyphen-as-dash).
14. **Mid-sentence colons**: OK before lists/examples, not as mid-sentence connectors.
15. **Boldface overuse**: don't bold every proper noun or acronym.
16. **Inline-header lists**: convert `**Perf:** Perf improved...` to prose; bold lead-ins ending in a period with genuinely new detail (`**Schema in TypeScript.** Tables live in one file.`) are fine.
17. **Title case headings** -> sentence case.
18. **Decorative emojis** -> remove from headings/bullets.
19. **Curly quotes** -> straight quotes.

### Communication & filler
20. **Chatbot phrases**: "I hope this helps!", "Let me know if...", "Of course!", "Certainly!", "Found the smoking gun!" -> delete.
22. **Sycophancy**: "Great question!", "You're absolutely right!" -> answer directly.
23. **Filler**: "In order to" -> "To"; "Due to the fact that" -> "Because"; delete "It is important to note that".
24. **Excessive hedging**: "could potentially possibly..." -> "may".
25. **Generic conclusions**: "The future looks bright." -> concrete facts/plans.

### Jargon & plain speech
26. **Abstract metaphor nouns**: substrate, wedge, vector, locus, vantage, nexus, primitive (noun), harness (metaphor), surface ("API surface"), bedrock, scaffolding (metaphor), modality, paradigm, gold-plating, ratchet (metaphor), evacuate (moving code), endgame, north star, flywheel -> concrete word (base, add, way, move out, last phase, etc.).
27. **Mechanism/numbers over feelings**: replace vague praise ("SQL you can read") with concrete facts/numbers ("`.toSQL()` returns the exact query"). Cut any sentence that could appear unchanged in another project's docs.
28. **Split dense sentences**: one idea per sentence; break sentences requiring backtracking.
29. **Active voice**: name the actor ("the loader parses the file", not "is parsed by"); passive only when actor is unknown/irrelevant.
30. **Cut adverbs / stronger verbs**: replace "runs quickly" / "significantly improves" with strong verbs or measured numbers.
31. **Plain words**: utilize/leverage -> use; facilitate -> help; numerous -> many; in the event that -> if.
32. **Mannered prose**: replace aphorisms, rhetorical fragments, personified code, and figurative verbs ("a dial worth turning" -> "a parameter worth varying") with literal phrasing.
33. **Over-compression**: in user-facing prose, write whole sentences with articles and verbs; spell out arrows and abbreviations instead of symbol-speak.
