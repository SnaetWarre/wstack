---
name: leaving-pr-comments
description: Format and post GitHub PR/review comments and replies for the user.
---

# Leaving PR comments

Adapted from `t3dotgg/tstack` (MIT). Covers top-level PR comments, inline review comments, replies, and dismissal reasons. Excludes PR descriptions, commit messages, and verbatim user text.

## Writing (`unslop`)

Lead with the conclusion. Cite the code, behavior, check, or repro. Keep it short (no thanks, filler, or "looking into this"). Separate checked facts from opinions.

## Attribution

Start every comment posted from the user's GitHub account with one note:

```md
> [!NOTE]
> <model or harness> responding on behalf of <user>

Comment starts here.
```

- Use the model name reported by your harness (or harness name if none; never guess) and the user's name/GitHub login.
- Note contains only that line; body goes below. Say it once (no footer/signature/HR).
- Multi-comment reviews: put the note only in the top review summary, not inline comments.
- Comments only — commits/PR bodies follow host attribution rules (omit if optional).

## Posting

- Audit text, quotes, and attachments for secrets/PII before posting.
- Check Markdown rendering; confirm GitHub returned the comment/review URL.
- Resolve a review thread only after the reply posts.
