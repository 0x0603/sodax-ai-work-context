---
type: brief
repo: sodax-sdks
github: 758
status: Active
next: Fix the four reproduced review findings in PR 759.
updated: 2026-12-11
---

# Swap refund address review

## State

- Reviewed local commits `4617ead9` and `3c51be93` against `a391a411`, the two pre-existing untracked refund test harnesses, and a demo refund input added during the session.
- Four correctness findings reproduced; no implementation changes made.
- Issue 758 has an approved plan; PR 759 implements it.
- Review is complete; fixes remain pending.

## Blocked on

No blocker for review. Contract source access returned 404; deployed hub-wallet authentication was verified with read-only mainnet simulation instead.

## Next action

Fix cancellation routing, zero-identity validation, readiness query keys, and same-recipient trustline accounting. See `outcome.md`.

## File map

| Question | File |
| --- | --- |
| Scope and acceptance criteria | `issue.md` |
| Review approach | `plan.md` |
| Reproductions and validation | `process.md` |
| Findings and next work | `outcome.md` |

## Landmines

The signed cancellation tests mock `spoke.sendMessage`, which hides hub-wallet sender authentication. Existing untracked tests were preserved. The first root typecheck raced package declaration generation; a second run after builds passed.
