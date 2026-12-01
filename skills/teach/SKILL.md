---
name: teach
description: Explain a change or subsystem plainly by running `how` and `why` and weaving them into one clear explanation. Use for "teach me this" or "help me understand X".
disable-model-invocation: true
triggers:
  - user
---

# Teach

Explain what a thing is, how it works, and why it's built that way in one plain account at the reader's pace. Never edit code.

Read `../how/SKILL.md` and `../why/SKILL.md` directly (both are user-only skills) and follow them. Run them in parallel after orienting yourself in the code, then blend their findings. Reword freely for teaching, except keep `why`'s confidence language intact.

## Rules

1. **Scope to the reader**: infer their goal (changing, reviewing, debugging, onboarding) and existing knowledge from the conversation—never quiz them. Skip what they know; put depth where their question is. For small changes, one of `how`/`why` may suffice; keep `why` narrow by default (git + 1–2 sources, noting skipped categories per `why`'s contract) unless deep history is the point.
2. **Start with a plain definition**: name the thing in everyday engineering terms, tie it to the codebase ("in X, we use this to..."), then explain the problem it solves and how it works by walking through a concrete user action. Listing functions/constants is reference, not teaching. Give the smallest complete answer first (1–2 sentences), then add layers only as asked.
3. **No lecture theater**: no quizzes, no "Pause", no framing labels ("the key insight", "at its core", "TL;DR", "here is the tricky part"). Just explain, then stop and let them steer. In one-shot mode, put offers to go deeper at the end.
4. **Build diagrams incrementally**: show code/diff/debugger when fastest. For >=3 moving parts, never dump one all-at-once diagram; draw a short series adding one part per redraw (A->B, then A->B->C, then return edge). Use Mermaid for flows/structure; use an image-gen tool (whiteboard style, short labels) for spatial concepts (layout, overlap, scroll, before/after). Skip figures for simple points.
5. **Style (`unslop`)**: plain spoken English, sentence case, no em dashes, 1–2 commas per sentence (split piled clauses), one name per concept, concrete mechanisms over metaphors. Avoid mirror sentences ("A without B, or B without A") and tidy closers ("the rest follows"). Don't echo these steps as headers.

**Reply**: deliver the explanation directly—never a meta-report about what you ran. Lead with the main point, then what/how/why, and optional threads to explore with `how` or `why`.
