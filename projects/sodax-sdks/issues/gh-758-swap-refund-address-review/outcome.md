---
type: outcome
repo: sodax-sdks
github: 758
status: Reviewed
updated: 2026-12-11
---

# Review outcome

- PR: https://github.com/gosodax/sodax-sdks/pull/759 (R0bi7).
- Scope: original commits `4617ead9`, `3c51be93`, plus Claude's uncommitted fixes for cancellation and readiness caching.
- Verdict: runtime fixes for findings 1 and 3 are correct; no new runtime regression identified. One stale-documentation nit remains.
- Hub PR: optional IF-11 note explaining that intent source address can differ from the depositor. Not a blocker per user direction.

## Current findings

1. P2 cancellation: fixed by rejecting the auto-resolved non-owner regardless of deadline. No new hub-wallet or relay routing is introduced. Explicit source-address overrides and Bitcoin TRADING remain unchanged.
2. Zero/burn identities: accepted as a deferred nit; the local burn test intentionally remains red.
3. P2 readiness cache: fixed by including `refundAddress` in `useSwapAllowance`'s query key, covered by a regression test.
4. Explicit refund to the depositor requiring extra trustline room: accepted as a deferred nit.
5. P3 documentation: the skill cancel paragraph at `packages/skills/skills/sodax-sdk/integration/knowledge/features/swap.md:427` and changeset line 8 still promise the removed post-deadline SDK path. Align them with the new owner-resolution behavior.

## Validation

All 111 tracked SDK test files passed (1,637 tests), plus 1,084 dapp-kit tests. The combined SDK command also picked up the user's local harness: 1,702 passed / one intentional burn test failed overall. A separate local cancellation group passed 21 tests. Root typecheck passed 16/16 tasks; changed-file Biome, AI dev files, doc links and generated pages passed. AI checks passed 9/9 tasks and SDK E2E passed 18/18 tests across five files.

## Authorization

No implementation changes or public GitHub comments were requested. Do not push to R0bi7's branch without his agreement. Keep the fix limited to findings 1 and 3; the user explicitly asked not to complicate it.
