---
type: brief
repo: builders-sodax-mcp-server
github: 166
status: In review — PR #167 (base feat/162-leverage-yield-tools), commits 575f74c + 7ef700c
next: parity items 1-5 (2353b5d) and the /simplify + /code-review fixes (28318db) pushed to PR #167; Sonic (item 7) planned in plan-parity.md, waiting on the user's word; then canaries with the user's wallet; retarget to development when #163 merges; hub docs PR #191 needs the bnUSD and NEAR facts
related_issues: [162, 147, 119, 79]
updated: 2026-12-07
---

# Money market tools · brief

## State in five lines

Issue #166 is open (2026-12-07). Coding started 2026-12-07 on the user's word, in worktree `builders-sodax-mcp-server-wt-166`, branch `feat/166-money-market-tools`; nothing is committed. The plan is the second pass, its approach run against the live hub. The SDK is used in parts: `build*Data` for the
hub call list, the server's own `adapter.message` and deposit builders for the transaction, the SDK's simulation as
the last check before signing. Status comes from the relay packet, then the lending pool's own event in the hub
receipt. EVM spokes first; Sonic and non-EVM families are later rows in a table. Seven tools, toolset `moneyMarket`.

## Where the code is (2026-12-07)

Worktree `builders-sodax-mcp-server-wt-166`, branch `feat/166-money-market-tools`, pushed as PR #167 (2 commits: the last-hop move, then the toolset).
Gates: lint, checkTs, 9,648 tests, build. `/simplify` and `/code-review` done and fixed. About 2,670 runtime lines.
Sources: EVM spokes, Solana, Stellar, NEAR, Injective for all four actions; Sui borrow/withdraw only (its deposit
target is read from chain, nothing to check it against); not Sonic. bnUSD is read-only for all four actions (the SDK's
merged bnUSD reserve gives other figures). Not proven: every chain end to end; a payout over a rate limit; a hub run
that fails.

## Blocked on

Nothing. The canary (G3) needs the user's wallet; commits, the PR and the issue edit wait for the user's word.
Settled: no backend lane (2026-12-04); `SWAP_SCOPES` and a health-factor warn line of 1.5 (2026-12-07).

## Next action

`plan-steps.md`: 31 tasks in 7 groups, by wave and agent. The plan is not posted on the issue; #162 has its plan as the first comment.

## Which file answers what

| Question | File | ~tok |
| -------- | ---- | ---: |
| What was asked | `issue.md` | 0.2k |
| Design, verified facts, tools, guards, states, what is unproven | `plan.md` | 3.3k |
| The tasks: group, how, output, which agent and wave | `plan-steps.md` | 3.5k |
| The PRs (code and hub docs) | `outcome.md` | 0.1k |
| Demo parity: items, approach, what is left out | `plan-parity.md` | 0.7k |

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
