---
type: brief
repo: sodax-sdks
github: 758
status: Reviewed
next: Share the follow-up review; align the two remaining stale cancel descriptions if desired.
updated: 2026-12-11
---

# Swap refund address review

## State

- Reviewed original commits `4617ead9` and `3c51be93`, then Claude's uncommitted fixes for findings 1 and 3.
- User corrected severity: findings 1 and 3 are P2; findings 2 and 4 are nits and deferred.
- The runtime fixes are correct in the reviewed working tree. One documentation nit remains in skill cancellation guidance and the changeset.
- The non-EVM harness is the user's local diagnostic file, not part of PR 759; its remaining intentional burn-test failure is not a PR test regression.
- PR 759 belongs to R0bi7. Review does not authorize code changes, public comments, commits, or pushes to his branch.

## Next action

Report the review and optional stale-documentation cleanup. See `outcome.md` for exact locations and `process.md` for verification.

## File map

| Question | File |
| --- | --- |
| Scope and acceptance criteria | `issue.md` |
| Review approach | `plan.md` |
| Reproductions and validation | `process.md` |
| Current verdict and follow-ups | `outcome.md` |

## Settled

Do not expand this fix to non-owner wallet deployment, new relay routing, zero-identity guards, or trustline accounting. The user explicitly wants a small fix. An IF-11 hub note is optional, not a release blocker.
