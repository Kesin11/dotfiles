# Reporting

## Security finding record

Classify each security or dependency finding as:

- Confirmed by a GitHub alert.
- Detected only by a local or repository scanner.
- Present in the dependency graph but unreachable or otherwise inapplicable.

Record package and version, dependency or call path, trust boundary, existing
mitigation, disposition, next action, and recheck date.

Do not treat a scanner-only finding as a reconciled GitHub alert. Leave
uncertain applicability open for owner review.

## Final report

Use one record per stable key with this status:

- `investigated`
- `committed`
- `pr-open`
- `merged`
- `blocked`
- `deferred`

For each stable key, report its source, status, baseline and tested SHAs,
validation, pull request URL, review and comment dispositions, merge SHA, and
post-merge result as applicable. Also report:

- Repository, canonical default branch, and baseline health.
- Eligible actions not performed, with the governing rule, reason, and required
  approval.
- Security-alert classification and reconciliation state.
- Self-review findings, tests, and checks.
- Remaining risks, blockers, owner decisions, next actions, and recheck dates.

Use `blocked` or `deferred` only with an owner action, next step, and recheck
date.

Do not claim completion while checks, review, cleanup, or alert reconciliation
are still pending.
