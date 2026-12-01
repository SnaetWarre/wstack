# Code Archaeology (git + in-repo)

**Contains**: commits, PRs/reviews (`gh`), inline comments/TODOs, ADRs, test names/assertions, co-changed files, CHANGELOGs, linked ticket IDs.

## Search
```bash
git log --follow --oneline -- <file>
git log -S '<exact_string>' -- <file>
git log -G '<regex>' -- <file>
git blame -L <start>,<end> <file>
git show <hash>
git log <old>..<new> -p -- <file>
git log -1 --format=%B <hash>
gh pr view <number> --json title,body,author,createdAt,mergedAt,labels,closingIssuesReferences,comments,reviews,files
rg -l -i 'architecture.decision' --glob '*.md'
rg -n -C2 '(TODO|FIXME|HACK|XXX|NOTE)' <target_file>
rg -l '<symbol>' --glob '*test*'
```

## Signal & Pitfalls
- **Good evidence**: PR problem statement, review debates, constraint comments, edge-case test names, ticket/incident refs, CHANGELOG entries.
- **Pitfalls**: squash-merge flattens branch commits (check PR body/comments); "small refactor" can hide behavior change (read diff); cargo-culted patterns (trace origin commit); skip bot commits (Dependabot/Renovate); never cite code/names themselves as intent.

## Return
For each relevant commit/PR/comment: verbatim quote, hash/PR#/file:line, author, date, and direct vs circumstantial.
