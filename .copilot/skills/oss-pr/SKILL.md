---
name: oss-pr
description: Enforce English-only policy for OSS PR artifacts that source code comments, test case names, PR title, PR description, and PR review comments. Triggered by "OSSのPR用" or similar OSS PR preparation requests.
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

Run `git diff main...HEAD` (or the appropriate base branch) to identify all modified files. For each changed file:

1. Read the file and locate any comments (inline `//`, block `/* */`, doc comments `/** */`) that contain non-English text.
2. Locate any test case names (`it(`, `test(`, `describe(`) that contain non-English text.
3. List every violation with file path and line number.

### Step 2 — Fix source code and test violations

For each violation found in Step 1:

- Translate the comment or test name to natural, idiomatic English.
- Preserve meaning exactly — do not shorten or omit details.
- Edit the file using the Edit tool.
