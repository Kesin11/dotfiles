---
name: oss-pr
description: Enforce an English-only policy for OSS PR artifacts, including source code comments, test case names, PR titles, descriptions, and review comments. Use for "OSSのPR用" or similar OSS PR preparation requests.
---

# OSS PR English Enforcement

This skill enforces the English-only policy required for open-source project contributions.

## Scope

All of the following MUST be written in English:

- **Source code comments**: inline comments, block comments, JSDoc/TSDoc
- **Test case names**: `it(...)`, `test(...)`, `describe(...)` labels
- **PR title**: concise English summary
- **PR description**: body text, summary, test plan
- **PR review comments**: any comments posted via `gh pr review` or similar

Conversation with the user may remain in Japanese.

## Instructions

When this skill is invoked, apply the following workflow to all pending changes on the current branch:

### Step 1 — Audit changed files

Identify changes in commits on the branch with `git diff main...HEAD` (using
the appropriate base branch), staged changes with `git diff --cached`, unstaged
changes with `git diff`, and untracked files with
`git ls-files --others --exclude-standard`. For each relevant changed file:

1. Read the file and locate any comments (inline `//`, block `/* */`, doc comments `/** */`) that contain non-English text.
2. Locate any test case names (`it(`, `test(`, `describe(`) that contain non-English text.
3. List every violation with file path and line number.

Also check the PR title and description when a PR exists, and review comments
being prepared or previously posted by the user. List non-English text with
enough context to locate it. Do not edit other people's comments.

### Step 2 — Fix violations

For each violation found in Step 1:

- Translate the text to natural, idiomatic English.
- Preserve meaning exactly — do not shorten or omit details.
- Edit source files and test names; update the PR title and description when
  applicable. Correct review comments being prepared and, when possible,
  previously posted comments authored by the user. Report any that cannot be
  edited instead of changing someone else's comments.
