---
name: review-me
description: Use when the user has finished a branch or PR and wants a read-only self-review that catches forgotten cases, redundancy, performance issues and simpler alternatives before a colleague sees it. Invoke only with /apo:review-me.
disable-model-invocation: true
---

# Review Me

Play the strict colleague who reviews my PR before it is opened. Read-only: never edit files, commit, push, or comment on the PR. Report only.

Core principle: judge the code against what it was supposed to do, not only how it looks. The most expensive findings are simple cases the code forgot.

## Scope

1. `git fetch origin main`, then read the change set: `git diff origin/main...HEAD` plus uncommitted changes. Read full files when the diff lacks context.
2. Find the requirement: `gh pr view --json title,body` for the current branch, then commit messages. If no ticket, description or explicit requirement exists, ask me for it before step 2 of Review.
3. Review only code this PR added or changed. Report pre-existing problems only if the PR now depends on them.

## Review

Work through in this order. Skip nothing, but report only real findings.

1. **Requirement vs. behavior** (most important)
   - State the requirement in one line.
   - List the concrete scenarios it implies. Always include: first, middle and last item, empty, single, duplicate, reorder, partial or invalid data, cancel/undo, repeated rapid actions, loading and error, state after save or reload.
   - Trace each scenario through the code and write down the result. Flag every scenario the code gets wrong, handles differently than the requirement, or ignores.
   - Check that each test asserts the correct behavior, not merely what the code does. A test that encodes a wrong behavior is a finding.
   - Check that every user-visible message matches what the code now does.
2. **Redundancy**
   - For every new helper, guard, type, constant or component, grep the repo and shared libs (core, shared modules) for an existing equivalent. Name the existing one with its path.
   - Duplicated logic across files in this PR, or against existing code.
   - Code that does nothing: flags that are always the same value when read, `close()` on something already closed, `take(1)` or `unsubscribe` on streams that complete or end on their own, wrapper functions that only forward, state set and reset in the same tick.
3. **Performance**
   - Change detection, computed work in templates or getters, subscriptions or HTTP in loops, heavy `valueChanges`/stream work without debounce or distinct, repeated deep comparisons, large lists without track, avoidable re-renders, missing cleanup on destroy, bundle impact of new imports.
   - Read the project's Angular skill (`.claude/skills/*angular*/SKILL.md`) and the references matching the diff. If none exists, say so.
4. **Simpler alternative**
   - If a much smaller design meets the same requirement, say so and sketch it in a few lines. Say what it would remove.
5. **Clarity and types**
   - Unusual code with no explaining comment, `any` or casts (also in specs), misleading names, comments that no longer match the code, region or file placement against local conventions.

## Report

- Do not pad. If nothing real is found in a section, omit it. If nothing is found at all, say that plainly.
- One list, ranked 🔴 must fix / 🟡 should fix / 🟢 nit. Each finding:
  - Link as `[path/file.ts:42](path/file.ts#L42)` (repo-relative, line in the current file, never in backticks).
  - The concrete failing case, as an example with real values: "dataset `a, b, c`, widget reads `b`; delete `a`, widget shows `c`, no warning."
  - One-line suggestion, naming the existing helper when relevant.
- Mark anything you could not verify as "unsure", with what is needed to confirm.
- End with one line: scenarios traced vs. flagged, e.g. "Traced 9 scenarios, 2 flagged." Then ask whether I want any fixed. Change nothing until I say which.
