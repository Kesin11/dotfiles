# Maintenance flow

## Authorization

A normal maintenance request authorizes this low-impact flow without additional
approval at each step:

`discover -> prioritize -> repair -> validate and self-review -> commit and push
-> create pull request -> review disposition -> revalidate -> merge safeguards
-> merge -> post-merge checks -> report`

Honor explicit stop points (`investigation-only`, `local-only`, `PR-only`, or
`no-merge`) and any failed gate. An eligible bot pull request is authorized to
merge.

The default authorization excludes:

- Releases, package publishing, release tags, and deployments.
- Permission broadening, spending, or external destinations.
- Substantial feature work.
- Secret or data deletion and other destructive operations.
- Direct edits to a bot-owned branch.
- Changes to this skill, maintenance automation policy, or other self-modifying
  maintenance instructions.

Create a pull request for an excluded change only when separately authorized.
Leave self-modifying changes unmerged for owner review.

## Worktree selection

Reuse an existing isolated worktree only when it is clean and starts from the
fetched canonical default branch. Otherwise, create a worktree from that
branch. Never switch, stash, reset, or clean the user's checkout.

## Work-item tracking

Give every item a stable key and keep bot pull requests, agent repairs,
default-branch health, and deferred risks separate. Group only work sharing a
dependency or validation boundary, and reuse existing tasks. Map each finding
to the repair and validation that covers it.

## Repair and pull request

For a validated low-impact repair, commit, push, and create a pull request
unless a stop point or policy gate applies.

Never modify a bot branch. If a low-impact repair is needed, create a separate
repair pull request that references it. Otherwise report the repair candidate,
validation plan, and required owner decision.

## Unmet gates

When a gate fails, stop and record:

- The failed condition and relevant revision.
- Any action that was eligible but not performed.
- The governing rule and reason for stopping.
- Required owner action or approval.
- The next action and recheck date.

Do not bypass or silently downgrade the gate.
