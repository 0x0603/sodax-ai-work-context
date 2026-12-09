---
type: review
repo: builders-sodax-mcp-server
github: 166
pr: 167
tags: [review, money-market, sui, bnusd, payout, canary]
updated: 2026-12-08
---

# PR #167 · /code-review of 4719758 (2026-12-08)

One `/code-review` of the PR at `4719758`: 1 important finding, 7 nits. Each was checked against the code and the SDK
at `@sdks@2.3.0-rc.4` (local clone `repos/client/sodax-sdks`). Fixed in `builders-sodax-mcp-server-wt-166`, not
committed yet.

## Fixed

- **Pool event did not check the reserve** (`events.ts`). A hub transaction with another reserve's event for the same
  hub wallet counted as this action having run. `hasPoolEvent` now also matches topic 1 against
  `record.poolReserve`. `mmPoolReserve` in `sodax.ts` sets it at prepare from the SDK's own config: the token's
  vault, or bnUSD's debt reserve for a bnUSD borrow or repay. That is the SDK's `getBorrowReserve` and
  `buildRepayData`, and the recorded hub receipts confirm it (their borrow and repay name `0x94dC…` = bnUSD). A
  one-off sweep matched `mmPoolReserve` to the pool call of every SDK-built call list: 872 token × action pairs, 0
  mismatches. `MmRecord` is new in this PR, so no record of the old shape exists.
- **Payout room failure named the wrong chain** (`reserves.ts`). The vault read runs under `chainRead(hub)` and the
  rate limit under `chainRead(payout chain)`, inside `payoutRoom`. Callers no longer wrap it.
- **Sui missing from the supply and repay tool descriptions and README**, left over from `af49f4c`. All four tools
  now use one `SOURCES` sentence.
- **Canary repay "max"** refused when the wallet holds less than the accrued debt: it falls back to `maxAmount`, as
  the withdraw does.
- **Stacked JSDoc blocks**: `checkBalance`, plus three more of the same kind this PR added (`guards.ts` SHUT/closed,
  `evm.ts` approveBatch, `common.ts` readyQuestion). Each comment is back on its own function.

Every new test fails with its fix reverted. Gates: checkTs, lint, 11,447 tests.

## Not adopted

- **Sui deposit target unpinned (important).** The suggested fix was to refuse a deposit that has no second source.
  That conflicts with the user's rule from `af49f4c`: trust the SDK's read, add no second-source gate.
- **`tx.value === amount` for native deposits.** This check would be wrong. The SDK's `scaleNativeMsgValue` multiplies
  HBAR's value by 10^10 on Hedera, so the check would refuse every Hedera native supply. Copying that scaling here
  would re-implement SDK logic.
- **Simulating a Sonic supply or repay that needs an approve.** The SDK refuses to simulate a hub deposit. An
  `eth_call` state override needs each token's allowance storage slot, which differs from token to token.
  `checkReserve` already refuses a paused or frozen reserve from a read at most 30 s old. This is an SDK gap: the
  user decides whether to file it.
- **Amount match on the pool event.** The record holds no hub amount, and a repay's event carries what was actually
  repaid. It is still unproven whether the relay ever runs two packets of one wallet on the same reserve in one hub
  transaction.
