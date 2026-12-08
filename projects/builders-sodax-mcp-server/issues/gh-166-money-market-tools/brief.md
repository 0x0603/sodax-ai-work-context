---
type: brief
repo: builders-sodax-mcp-server
github: 166
status: In review — PR #167 (base feat/162-leverage-yield-tools), head 3704fdc (5 commits, pushed 2026-12-08), no review yet
next: CI and review on PR #167 (overnight mission pushed as 3704fdc, agent-work/FINAL-REPORT.md) and hub PR #191 (dc02bab); then follow-ups D14-D19; Sui supply/repay waits on a decision (D4); Stacks not done (D12); MPC chains stay with task-mpc-relay-chains; Bitcoin and ICON dropped (user, 2026-12-07)
related_issues: [162, 147, 119, 79]
updated: 2026-12-08
---

# Money market tools · brief

## State in five lines

Issue #166 is open (2026-12-07). The code is PR #167, branch `feat/166-money-market-tools` (worktree `builders-sodax-mcp-server-wt-166` on both machines). The plan is the second pass, its approach run against the live hub. The SDK is used in parts: `build*Data` for the
hub call list, the server's own `adapter.message` and deposit builders for the transaction, the SDK's simulation as
the last check before signing. Status comes from the relay packet, then the lending pool's own event in the hub
receipt. EVM spokes first; Sonic and non-EVM families are later rows in a table. Seven tools, toolset `moneyMarket`.

## Where the code is (2026-12-08)

Worktree `builders-sodax-mcp-server-wt-166`, PR #167 head 3704fdc: 28318db plus the overnight mission (38
files, +1.85k/-0.33k; patch `agent-work/checkpoint-T7.patch`, report `agent-work/FINAL-REPORT.md`): cross-chain supply/repay (`toChain`, `toAddress`),
Sonic as source and payout, position without chain + `targetHealthFactor` + `collateralDropToLiquidationPercent`,
supply "max", review fixes (SDK `spoke.deposit` for deposits, no runtime viem, relay pre-read from Sonic, shared
`approveSpender`/`markOf` with bridge), then the fixes from two blind reviews and a blind agent test (cap figures
leave interest, hub wallets of every chain refused as targets, NEAR names must exist, `chainsRead`, markets supply
room capped by the reserve). Gates 2026-12-08: lint, checkTs, 9,737 tests, build, check:docs.
Sources: EVM spokes, Sonic, Solana, Stellar, NEAR, Injective for all four actions; Sui borrow/withdraw only. MPC
chains out (no SDK bump), Bitcoin and ICON dropped, Stacks not done. Hub card PR #191 updated locally, not pushed.

## Blocked on

Nothing technical. The issue edit waits for the user's word. Sui
supply/repay waits for the user's decision (a second source for its package id).

## Next action

The overnight mission is done and pushed (PR #167 `3704fdc`, hub PR #191 `dc02bab`, bodies updated): read
`agent-work/FINAL-REPORT.md`. Next: CI and review, then the deferrals in `agent-work/DECISIONS.md` (D14-D19).

## Which file answers what

| Question | File | ~tok |
| -------- | ---- | ---: |
| What was asked | `issue.md` | 0.2k |
| Design, verified facts, tools, guards, states, what is unproven | `plan.md` | 3.3k |
| The tasks: group, how, output, which agent and wave | `plan-steps.md` | 3.5k |
| The PRs (code and hub docs) | `outcome.md` | 0.1k |
| What was done when, on which machine | `process.md` | 0.6k |
| Features that would help an agent, proposed | `plan-agent-features.md` | 0.9k |
| Demo parity: items, approach, what is left out | `plan-parity.md` | 0.7k |
| SDK parity: every network and action the SDK has, gaps, order | `plan-sdk-parity.md` | 1.1k |
| Overnight mission: result, what is deferred and why | `agent-work/FINAL-REPORT.md`, then `DECISIONS.md` | 1.5k |

## Landmines

- A position belongs to `hubWallet(chain, address)`: supplied from Arbitrum, it can only be borrowed against or
  withdrawn by that address signing on Arbitrum.
- The SDK's money market partner fee is set on the SDK instance, not per call: a connection's fee can't be passed.
- `@sodax/sdk` 2.3.0-rc.4 (pinned) lacks `assertReleaseRecipientReady` and the MPC minimum that `main` has.
- Backend `/moneymarket/position/:userAddress` has no health factor; it comes from the SDK's on-chain read.
- The SDK's simulation returns yes or no, never a reason: work the reason out before it.
- The pool's liquidity is not what a chain can pay out: each vault holds a chain's token separately, under a cap
  per chain, and each EVM spoke lets a token out through a shared rate limit (bnUSD: 10,000 per ~5 days). All
  three are read before prepare (audit 2026-12-07).
- `viem` is a devDependency: no decoding at runtime, fixtures decode in tests.
- From Sonic there is no SDK simulation and `checkSent` expects an intent log: its own stage.
- Aave caps are checked against the total with interest to the block: a figure offered at the exact room is refused
  next time. Offered figures leave 35 minutes of interest (`capLeft`, `MM_LATEST_SEND_MS`).
