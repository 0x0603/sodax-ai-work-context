---
type: outcome
repo: sodax-sdks
github: 758
status: Reviewed
updated: 2026-12-11
---

# Review outcome

- PR: https://github.com/gosodax/sodax-sdks/pull/759
- Reviewed commits: `4617ead9`, `3c51be93`.
- Verdict: changes requested; no implementation changes or public review comments submitted.
- Hub PR: needed before the child PR is ready for review. The optional refund recipient changes the content of the IF-13 intent source-address field consumed by contracts, solver and backend. Record the depositor/refund-recipient distinction and verify consumers before documenting it as supported.

## Findings

1. P1 — A non-owner cancel after the deadline is sent to the original owner's hub wallet and fails wallet authentication (`SwapService.ts:1622-1629`; fixed destination in `buildCancelRelayData`). Verified with mainnet simulation and the existing non-EVM test.
2. P1 — Encoded-recipient zero checks accept underlying zero/burn identities because of serialization prefixes or TON wallet hashing (`SwapService.ts:265-267`). Existing non-EVM harness fails on four families.
3. P2 — `useSwapAllowance` omits `refundAddress` from its readiness query key, reusing cached readiness when the refund recipient changes (`useSwapAllowance.ts:27-39`; changed SDK behavior at `SwapService.ts:1032`). A diagnostic regression test fails.
4. P2 — Explicitly refunding to the depositor incorrectly requires free trustline room for the full input (`SwapService.ts:1035`). The otherwise identical default-refund request succeeds. Verified against the real readiness implementation with a mocked full Stellar trustline.

## Validation

SDK: 1,702 pass / 2 failures in the pre-existing local harness. dapp-kit: 1,083 pass. E2E: 18 pass. Root typecheck: 16/16 pass after builds completed. Read-only lint: no errors. AI and docs checks: pass.

## Advisory

The existing AI-drift PR comment also identifies stale `CreateIntentParams` references in the leverage-yield knowledge page after introducing `VaultSwapIntentParams`. The structural AI gate passes despite these prose contradictions.
