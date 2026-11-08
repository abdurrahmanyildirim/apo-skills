---
name: cleanup-before-review
description: Final pre-review pass on the current branch. Finds and auto-fixes debug leftovers, dead code and stale JS docs in the diff against origin/main. Invoke only with /apo:cleanup-before-review.
disable-model-invocation: true
---

# Cleanup Before Review

Last check before opening or updating a PR. Fix leftovers automatically. Do not ask for approval. Do not commit or push. Do not run or check tests.

## Scope

1. `git fetch origin main`, then collect the change set: `git diff origin/main...HEAD` plus uncommitted changes.
2. Only touch lines and symbols this PR added or changed, plus symbols orphaned by this PR's deletions (see Dead code), even in unchanged files. Report other pre-existing problems instead of fixing them.

## Checks

1. **Debug leftovers** in added lines: logging, `debugger`, commented-out code, PR-added TODOs, focused/skipped tests, temporary files, hardcoded test values.
2. **Dead code** made unused by this PR, or added but never used: imports, variables, methods, inputs/outputs, components, styles, translation keys, files.
   - Added code: grep each new symbol; no usage outside its own definition and specs means remove it.
   - Deleted code: for every function, method, property, or file the diff deletes, list what it referenced (read the `-` lines). Grep each referenced symbol repo-wide (templates, stories, string references included), excluding its own definition and specs. Zero external hits means it is now dead, even in an unchanged file: remove it. Repeat for what the removed symbol referenced, until nothing new turns up.
   - A hit inside the symbol's own definition never counts as a usage.
   - If unsure (dynamic or string-based references), keep it and report.
3. **Stale JS docs and comments** on code this PR changed: JSDoc/TSDoc whose description, `@param`, `@returns`, or `@throws` no longer matches the signature or behavior, and inline comments describing old behavior. Update or remove them. Remove docs for deleted params. Do not add docs or comments where none existed.

## Report

Short. Per check: what was fixed (`file:line`). Then: left unfixed and why, pre-existing issues.
