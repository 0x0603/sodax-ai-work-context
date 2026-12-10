---
type: brief
repo: builders-sodax-mcp-server
github: 166
status: In review — PR #167 (base feat/162-leverage-yield-tools), head 6512bf9 (9ce8de6 /code-review fixes, 46e5110 agent-test fixes, merged over 07cd737; pushed 2026-12-09); hub PR #191 at 3cdd048
next: real tx runs before merge: one action per non-EVM family, a supply into another chain's position, Sonic (Base EVM runs done, PR body says so); user to rule on the bnUSD withdraw bound (see /code-review section); retarget to development once #163 merges; issue #166 body lags the PR (AC says off by default, "another address" out of scope); open: EVM rate limit read vs sodax-sdks#674; D14-D19; Stacks not done (D12)
related_issues: [162, 147, 119, 79]
updated: 2026-12-10
---

# Money market tools · brief

## State in five lines

Issue #166 is open (2026-12-07). The code is PR #167, branch `feat/166-money-market-tools` (worktree `builders-sodax-mcp-server-wt-166` on both machines). The plan is the second pass, its approach run against the live hub. The SDK is used in parts: `build*Data` for the
hub call list, the server's own `adapter.message` and deposit builders for the transaction, the SDK's simulation as
the last check before signing. Status comes from the relay packet, then the lending pool's own event in the hub
receipt. EVM spokes first; Sonic and non-EVM families are later rows in a table. Seven tools, toolset `moneyMarket`.

## Where the code is (2026-12-08)

Latest: head `4719758`. After the dual review: base merged (`40a05ac`), SDK bugs left to the SDK (#738, #739), Sui
supply/repay on through the SDK, Sonic's own steps in `hubPathOf` (`2364a5a`), then a reuse refactor across swap,
bridge, leverage and money market (`cf7adc8`, see process.md), then the NEAR account-first fix from
`review-followup-2026-12-08.md` (`4719758`). Gates: lint, checkTs, 11,443 tests, build, check:docs.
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

## Review of the follow-ups (2026-12-08, machine 2)

`765ffe5`, `af49f4c`, the merge `40a05ac` and `a6fefa5` reviewed in a separate worktree: sound, CI green. Recorded,
not re-asked: what the user's "SDK as-is, Sui on" means (Sui trusts the RPC's `latest_package_id`; live bnUSD
`supplied` 253,777 vs 8,055 true, `borrowCap` shown as 2.5e23). One fix made, uncommitted: `readRecipient` awaits
the NEAR account check first, so a missing name is refused at once (worktree `wt-166-near` at `cf7adc8`, patch
`patch-near-account-first.patch`, 11,444 tests). Details: `review-followup-2026-12-08.md`.

## /code-review of 220790e (2026-12-08)

Five findings. Three are consequences of the user's "SDK as-is, Sui on" rule, already filed or recorded: e-mode
figures (#738), Sui deposit package from the RPC (`review-followup-2026-12-08.md`), and the bnUSD withdraw bound, which
the follow-up got wrong: `checkReserve` and `reserveRoom` cap a withdraw by `availableLiquidity`, which for bnUSD is the
mint room (#739), so a bnUSD withdraw above it, or any once the mint limit is hit, is refused. Live mint room ~96.8k.
Open for the user: leave it to #739 or skip that bound for a bnUSD withdraw. Fixed and pushed as `7970f64`: the
supply/repay descriptions and README still said Sui can't start them (one `SOURCES` string now). Dropped: the 14
hub-wallet reads per prepare; the SDK caches `getUserHubWalletAddress` (`hubAddressMap`), so only a signer's first
prepare reads them.

## Quality review (2026-12-08)

Uncommitted in `wt-166`, on top of `7970f64`: the non-EVM source list is one constant (`MM_NON_EVM_CHAINS`), held
to `mmChains()` by a test (revert-checked: dropping Sui fails it); the warn line in tool and server texts reads
`HEALTH_FACTOR_WARN`; `isInAction` replaces six family checks; `holdsPositions` became `isMmChain`, used for the
position and payout chain checks; `positionTarget` returns its chain's type; `owns` is `ownerHubWallet`; `mostOut`
takes its minimum with two `if`s; duplicate doc comments merged; `checkSupplyRoom` takes only a supply or a repay.
Rendered tool and server texts unchanged. Gates: lint, checkTs, 11,445 tests, check:docs. Dropped as not worth it:
renaming file-private `openFor`/`shown`/`hubRefused`, merging `listedToken`/`vaultOf`, a shared min helper,
removing the type-required `?? 0n`, and `checkPayout`'s default read (9 test calls use it).

## /code-review of e85f196 (2026-12-09)

Scope: only what is new since `7970f64`, the base merge `1f0bd7c` and the quality refactor `e85f196`. CI green, no
reviews yet. The refactor is behavior-neutral (each `isInAction`, `isMmChain`, `mostOut` and `target.type` change
checked against the old code). One finding from the merge: the base added `logRelayData` (`34453ac`) so a Solana
prepare logs the relay data its chain commits only the hash of; bridge and swap call it, the money market's `ready()`
in `prepare.ts` doesn't, though `track.ts` submits `record.relayData` for Solana. A lost MM record from Solana
(in-memory restart, cutover) can't be relayed by hand, and README "each prepare from Solana logs it" is wrong for
it. Fixed and pushed as `594c461`: an `"action.id"` key in `logRelayData`'s fields, `ready()` calls it, README names
`action.id`; a test, revert-checked. Gates: lint, checkTs, 11,467 tests, build.

## Full /code-review of 594c461 (2026-12-09)

Six findings, all nit; none must fix (the one must, the Solana relay-data log, was `594c461`). Should fix, cheap and
caused by this PR: (1) `decisions/track.ts:82` `not_found` asks "Do you have the {field}…?" with `[field]` as the
answer, shared by all four products: ask "What is…" again, without the tool name; (2) `analytics.ts:135` `dst_chain`
misses MM track's `toChain` and a supply's `position.chain`; (3) `track.ts:242` `strandedOf` shows the hub wallet's
whole balance as "which the supply sent there": word it as what the wallet holds now. Dropped (keep simple): native
repay "max" leaves no gas (wallet refuses, nothing lost), a failed Sonic read in `payoutRoom` named as the payout
chain (earlier hub reads fail first), the canary's repay "max" under a server partner fee (by-hand script). Verified in
code. The three should-fix items are `6b9d326` (pushed, gates green: 11,470 tests), each test revert-checked. Also found: README deploy steps say "both stores" (from #161), now four stores; fix on #163, merge up.

## Review of 434e686 and 9c6829b (2026-12-09)

Sound: the landing cards hide with their toolset (test checks all four), every switch now defaults on, tests, README,
`.env.example` and file headers agree; the PR body already says so and puts the real transaction runs before the
merge. Only consequence: the hub card still said "off unless ...=true", fixed on #191 as `3cdd048`. Note, not fixed:
the `all` profile with a key now serves about 63 tools (was about 45, estimated from README tables). Not a problem in
current Cursor: it loads MCP tool definitions on demand (app since ~2.3, CLI since 2026-09); the old 40-tool cap is gone.

## Stack update (2026-12-09)

`development` (#165, Cline/Roo Code docs) merged up: #161 `2ca8388`, #163 `6c68969` (also `ec2e368`, README release
wait says "every store" and "anything prepared then"), #167 `07cd737`. One conflict, `src/public/index.html`: kept
#167's wording, took #165's intent (no Gemini CLI as SSE-only, Cline/Roo Code line), and the FAQ JSON-LD line too.
Gates green on each (5,492 / 9,103 / 11,470 tests). `swapSafety.test.ts` flakes about 1 in 2,000 runs: its
`/abandon|Ab3-|abab/` check also matches a random `requestId` with `abab`; a rerun passes. Not fixed (pre-existing).
`wt-162` holds another session's uncommitted leverage work, 18 behind; #163 was updated from detached `wt-163`.

## /code-review of 4719758 (2026-12-08)

1 important finding and 7 nits, each checked against the code and the SDK. Fixed in `wt-166`, committed as `9ce8de6`
(pushed 2026-12-09): the pool event now matches its reserve (`mmPoolReserve`, with bnUSD's debt reserve for a borrow or repay), payout read
failures name the chain that failed, the supply and repay descriptions list Sui, the canary repay falls back to what
the wallet holds, and stacked JSDoc blocks are split. Not adopted: the Sui pin (the user's trust-SDK rule), a native
`value === amount` check (breaks Hedera), and Sonic approve-case simulation (an SDK gap). Details:
`review-codereview-2026-12-08.md`.

## Agent test and its fixes (2026-12-09)

A naive agent on Docker with real funds on Base found withdraw "max" refused (High), a Solana signature not read
before the relay, and other users' hub wallets accepted as `toAddress`. Fixed as `46e5110`, the whole diff reviewed
(4 regressions of the fixes found and fixed), merged with origin as `6512bf9` (11,490 tests). Details:
`agent-test-2026-12-09.md`.

## Blocked on

Nothing on the code. Before the flag goes on: the real transaction runs listed in the PR body. Open for the user: keep
the EVM rate limit ABI reader and comment on sodax-sdks#674, or drop it.

## Next action

The real transaction runs the PR body lists, before #167 merges (the tools are now on by default); retarget to
`development` once #163 merges; D14-D19.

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
| Review of the follow-ups (765ffe5..a6fefa5), the NEAR account-first fix | `review-followup-2026-12-08.md` | 1.2k |
| /code-review of 4719758: what was fixed, what was not adopted and why | `review-codereview-2026-12-08.md` | 0.8k |
| Naive-agent test on Docker with real txs: what held, 7 findings with fixes | `agent-test-2026-12-09.md` | 1.4k |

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
