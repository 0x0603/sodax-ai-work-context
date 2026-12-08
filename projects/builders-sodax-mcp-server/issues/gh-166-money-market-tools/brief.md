---
type: brief
repo: builders-sodax-mcp-server
github: 166
status: In review — PR #167 (base feat/162-leverage-yield-tools), head cf7adc8 (reuse refactor across products, pushed 2026-12-08); hub PR #191 at 81a21d4
next: CI and review on cf7adc8; retarget to development once #163 merges; real tx runs before the flag goes on; open: EVM rate limit read vs sodax-sdks#674; D14-D19; Stacks not done (D12)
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

Latest: head `cf7adc8`. After the dual review: base merged (`40a05ac`), SDK bugs left to the SDK (#738, #739), Sui
supply/repay on through the SDK, Sonic's own steps in `hubPathOf` (`2364a5a`), then a reuse refactor across swap,
bridge, leverage and money market (`cf7adc8`, see process.md). Gates: lint, checkTs, 11,443 tests, build, check:docs.
The paragraph below is the state before that.

Worktree `builders-sodax-mcp-server-wt-166`, PR #167 head 3704fdc: 28318db plus the overnight mission (38
files, +1.85k/-0.33k; patch `agent-work/checkpoint-T7.patch`, report `agent-work/FINAL-REPORT.md`): cross-chain supply/repay (`toChain`, `toAddress`),
Sonic as source and payout, position without chain + `targetHealthFactor` + `collateralDropToLiquidationPercent`,
supply "max", review fixes (SDK `spoke.deposit` for deposits, no runtime viem, relay pre-read from Sonic, shared
`approveSpender`/`markOf` with bridge), then the fixes from two blind reviews and a blind agent test (cap figures
leave interest, hub wallets of every chain refused as targets, NEAR names must exist, `chainsRead`, markets supply
room capped by the reserve). Gates 2026-12-08: lint, checkTs, 9,737 tests, build, check:docs.
Sources: EVM spokes, Sonic, Solana, Stellar, NEAR, Injective for all four actions; Sui borrow/withdraw only. MPC
chains out (no SDK bump), Bitcoin and ICON dropped, Stacks not done. Hub card PR #191 updated locally, not pushed.

## Dual review (2026-12-08)

Two blind reviews of `3704fdc`, verified against code and SDK, fixed in the worktree, uncommitted: NEAR names nobody
holds refused for every product, `max*` figures in chain decimals, bnUSD borrow/repay by its debt reserve's state,
NEAR rate limit read, sender check shared, record and payload builders slimmed. Gates green; one live contract test
fails on bridge-api drift. Pushed as `765ffe5`, PR body updated. Hub PR #191: two NEAR gotchas on the card
(`efe9bc1`) and NEAR's `get_rate_limit` in IF-36 (`7c50ca8`), body updated. Details: `review-dual-2026-12-08.md`.

Follow-up (user, 2026-12-08): SDK as-is, no local fixes; Sui supply/repay on. Workarounds removed, SDK bugs filed as
gosodax/sodax-sdks#738 and #739. Pushed: #167 `af49f4c`, hub #191 `81a21d4`, both bodies updated; see the last
section of `review-dual-2026-12-08.md`.

Merge (user chose merge over rebase, 2026-12-08): `40a05ac` merges `feat/162-leverage-yield-tools`; follow-up
`a6fefa5`; both pushed, PR body updated, PR mergeable. 8 conflicted files resolved: token tools take the base's `served` products plus the money market's own list
and labels; `alertOperator` is async, so `alerted` is true only once Discord took the post (mm hub_refused awaits
it); the base dropped the `failed` outcome as unused, kept here for a borrow or withdraw the pool refused (moved
nothing); the partner fee tip names the borrow. MM inherits the byte-boundary mark and the reverted-tx resend
exception through the shared follow. On top (`a6fefa5`): mm instructions take the base's resend wording; B#15, one
`sendStepsText` in `decisions/common.ts` for bridge, intent and money market (a lone EVM swap step is now named
"the swap step", not "the steps in order"). Gates: 11,438 tests, lint, checkTs, build, check:docs; contract 36/37
(bridge catalog drift).

## Blocked on

Nothing on the code. Before the flag goes on: the real transaction runs listed in the PR body. Open for the user: keep
the EVM rate limit ABI reader and comment on sodax-sdks#674, or drop it.

## Next action

CI and review on PR #167 at `cf7adc8`; retarget to `development` once #163 merges; then the real transaction runs and
D14-D19.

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
| Dual review of 3704fdc: findings, fixes, what was not adopted | `review-dual-2026-12-08.md` | 1.4k |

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
- No local fix of SDK behavior (user rule): SDK bugs go to gosodax/sodax-sdks (#738 e-mode, #739 merged bnUSD).
- Aave caps are checked against the total with interest to the block: a figure offered at the exact room is refused
  next time. Offered figures leave 35 minutes of interest (`capLeft`, `MM_LATEST_SEND_MS`).
