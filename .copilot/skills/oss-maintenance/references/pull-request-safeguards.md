# Pull request safeguards

## Merge checklist

These conditions must pass before any maintenance pull request can merge:

- It is non-draft and targets the intended base, which for a bot pull request
  must be the canonical default branch.
- The full diff is within scope. A bot diff must contain only its intended
  dependency or generated update.
- The current head is exactly the revision reviewed and tested.
- Required checks, approvals, review states, and branch protections pass.
- It is mergeable with no conflict or queue blocker.
- No requested or running Copilot review or required review thread remains
  pending.
- No agent modification was pushed to a bot-owned branch.

Merge by default when every condition passes and the change is eligible under
the authorization policy. Otherwise record each failed condition, next action,
and required owner action.

For agent-owned pull requests, also confirm that the change is a low-impact
maintenance repair.

## Copilot review disposition

Ensure any required Copilot review reaches a terminal state. Do not merge while
it is pending, unavailable, or failed. Recheck for a bounded interval; then
record it as a blocker with the next action.

Classify every review comment as `valid`, `inapplicable`, or `deferred`:

- `valid`: Fix the finding, add focused tests when needed, revalidate, reply
  with the change, and resolve the thread.
- `inapplicable`: Reply with evidence and leave a required conversation open if
  the explanation is not accepted.
- `deferred`: Do not merge unless repository policy permits the deferral and
  the owner has accepted it.

If the head changes, rerun head-dependent review, validation, and mergeability
checks.

## Merge and post-merge checks

Use the allowed merge method and pin it to the reviewed head. Merge
dependency-sensitive pull requests one at a time, and apply any stricter
documentation-only policy.

After each merge:

1. Record the merge commit and confirm default-branch CI.
2. Inspect affected security scans and release-related workflows.
3. Separate merge-caused failures from existing failures or unmerged fixes.
4. Separate landed fixes from delayed alert reconciliation.

Pull requests that change this skill, maintenance automation instructions, or
other self-modifying maintenance policy must remain unmerged until the owner
reviews them.
