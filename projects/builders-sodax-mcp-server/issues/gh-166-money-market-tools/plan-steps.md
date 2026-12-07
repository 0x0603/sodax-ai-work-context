---
type: plan
repo: builders-sodax-mcp-server
github: 166
updated: 2026-12-07
related_issues: [162]
tags: [money-market, mcp, steps, tasks]
---

# Money market tools · the tasks

Design and facts: `plan.md`. This file is the work: 7 groups, 31 tasks, each with how it is done and what shows it
is done. Paths are in the MCP repo, worktree `builders-sodax-mcp-server-wt-166`, branch
`feat/166-money-market-tools` (from `feat/162-leverage-yield-tools` at `7e2f866`). Baseline on the untouched branch,
2026-12-07: lint, checkTs and vitest all pass.

## Who does what, and when

No commits by any agent: all work stays in the one worktree, each agent on its own files. The lead (the main
session) runs the full gates between waves.

| Wave | Agent | Tasks | Owns (nobody else edits) |
| --- | --- | --- | --- |
| 1 | `foundation` | A1–A7 | the shared files, once: `toolsets.ts`, `server.ts`, `shared/errors.ts`, `shared/states.ts`, `shared/sources/types.ts`, `tools/decisions/common.ts`, `tools/swap.ts`, `decisions/products.ts`; the contract `moneyMarket/types.ts`; every stub |
| 2 | `chain` | B1–B6 | `services/sodax.ts` and its tests, `moneyMarket/__fixtures__/` |
| 2 | `reads` | C1–C5 | `moneyMarket/catalog.ts`, `reserves.ts`, `position.ts`, the two read tools in `tools/moneyMarket.ts`, their decisions |
| 2 | `follow` | D1–D5 | `shared/lastHop.ts`, `bridge/track.ts` (the move only), `moneyMarket/events.ts`, `records.ts`, `track.ts` |
| 3 | `prepare` | E1–E7 | `moneyMarket/sources.ts`, `guards.ts`, `prepare.ts` |
| 4 | `tools` | F1–F6 | the five action tools in `tools/moneyMarket.ts`, `decisions/moneyMarket.ts`, next-action files, README, e2e script |
| 5 | lead | G1–G4 | gates, `/simplify`, `/code-review`, the canary with the user |

Wave 2's three agents run at the same time. Each codes against the stubs wave 1 left, and tests with those stubs
mocked, so none waits for another.

## Rules for every task

- No new dependency. No `viem` at runtime (tests may use it). No change to `shared/follow.ts` beyond what the new
  product name forces.
- A chain read goes through `bounded` and fails as a bare error; a caller turns it into `CHAIN_UNAVAILABLE`. A failed
  read is never reported as 0.
- Internally amounts are `bigint` base units; a tool result gives token units as a string (`shared/units.ts`).
- A task is done when its own tests pass and `pnpm exec tsc --noEmit` shows no error in its files.
- Comments say why, in a line or two, as the files around them do. No issue or decision numbers in code.

## A · Foundation (wave 1)

| # | Task | How | Output |
| --- | --- | --- | --- |
| A1 | The toolset entry | `toolsets.ts`: `moneyMarket: { keyed: true, scopes: SWAP_SCOPES, envFlag: "SODAX_MONEY_MARKET_TOOLS_ENABLED", defaultOn: false }`; fix every place the compiler then names (`STORES`, `COMPOSITION`, profiles, health, the doc comment of `readSwitch`). | With the flag unset no `sodax_mm_*` tool is listed; with it on, the registrar runs. The toolset tests list four keyed toolsets. |
| A2 | The product name | `shared/errors.ts`: `Product` gains `"moneyMarket"`; `NOUN.moneyMarket = "money market action"`; `SERVICE` gains the value `"relay"`. Follow each `Record<Product, …>` and switch the compiler names. | checkTs passes; no existing sentence changes for swap, bridge or leverage (their tests are untouched). |
| A3 | The contract | `services/moneyMarket/types.ts`: `MmAction`, `MmReserve`, `MmUserSummary`, `VaultShare`, `RateLimit`, `MmRecord`, the prepare input and result types. Types only. | One file every later agent imports from; documented field by field (unit, decimals, what `null` means). |
| A4 | Stubs | Each function of groups B to E exported with its final signature and a body that throws `not implemented`: in `sodax.ts`, `moneyMarket/{catalog,reserves,position,records,events,track,sources,guards,prepare}.ts`. | Wave 2 and 3 compile against them from the first minute. A list of the stubs in the agent's report. |
| A5 | Step and message kinds | `shared/sources/types.ts`: `MESSAGE_KINDS` gains `"borrow"`; `StepKind` gains `"supply"`, `"repay"`. Find the places that list kinds (`rg '"withdraw", "cancel"'`, the next-action schema, `Batch.replaces`). | checkTs passes; the next-action schema test lists the new kinds. |
| A6 | The new follow reason | `shared/states.ts`: `NeedsSupport` gains `"hub_refused"`. Every switch and every test that lists the reasons (`rg cancel_unconfirmed`: 10 files). | The track decision has a sentence for `hub_refused`; fixtures list it. |
| A7 | The token purpose | `decisions/common.ts`: `TokenPurpose` gains `"moneyMarket"`; `tools/swap.ts` `catalogFor`; `server.ts` `purposeOf`; `COMPOSITION.moneyMarket` with an empty registrar, a first instructions text and the `withBuilder` line (use `sodax_mm_position`, not `sodax_get_user_position`, which takes a hub wallet). | `sodax_resolve_token` and `sodax_get_balance` accept `for: "moneyMarket"` (answering from the stub until C1). Tool snapshot updated. |

Wave 1 is done when: lint, checkTs and vitest pass on the whole repo.

## B · Chain and SDK reads (wave 2, `services/sodax.ts`)

| # | Task | How | Output |
| --- | --- | --- | --- |
| B1 | `mmReserves()` | `moneyMarket.data.getReservesHumanized()` + `formatReservesUSD`, in one `bounded`. Map to `MmReserve`: APY as a percent, LTV and threshold in bps, liquidity and caps in the vault token's units, the state flags, the price, the e-mode category. | A unit test over a recorded SDK answer (fixture) checks each field of two reserves, one frozen. |
| B2 | `mmUserSummary(hubWallet)` | `getUserReservesHumanized` + `formatUserSummary`. Health factor `null` when there is no debt. The user's e-mode category kept. | Test: a wallet with debt, one without, one in an e-mode. |
| B3 | `vaultShares(vault)` | `EvmVaultTokenService.getTokenInfos` + `getVaultReserves` in one bounded read on the hub: per chain token of that vault `supported`, `room` (cap less held), `held`, `decimals`. Reference: the probe `mm-audit.mjs`. | Test with a stubbed client. A read-only run prints USDC's shares and they equal the audit's shape (Avalanche far below the pool). |
| B4 | `spokeRateLimit(chainKey, token)` | EVM spokes only: the address from `assetManager.rateLimit()` (cached per chain), then `getAvailable(token)` and `tokenConfigs(token)`; two ABI items in this file. `null` where the chain has no such contract. Reference: `rl-probe4.mjs`. | Test with a stubbed client. A read-only run on Arbitrum returns bnUSD max 10,000. |
| B5 | `mmPayload(action, params)` | Over the four `build*Data`. Pure, synchronous. `undefined` if the SDK throws. | One golden fixture per action (`__fixtures__/mm-payloads.json`), and a test that decodes each with viem and asserts every call's target, function and arguments. A second withdraw and borrow fixture pays out to another chain. |
| B6 | The deposit and the two simulations | `buildMmDeposit(params)`: `spoke.evm.deposit` raw to the hub wallet with the payload; the call `rebuildSwapTx` makes is lifted into one helper both use. `simulateMmDeposit` and `simulateMmMessage` over `spoke.simulateDeposit` / `simulateRecvMessage`: a boolean; a failed read throws. | `rebuildSwapTx`'s tests unchanged. A read-only run: a 1 USDC supply from Arbitrum simulates `true`; a borrow by an empty wallet `false`. |

## C · Read tools (wave 2)

| # | Task | How | Output |
| --- | --- | --- | --- |
| C1 | The catalog | `moneyMarket/catalog.ts`: a `TokenCatalog` from the packaged `moneyMarketSupportedTokens`, built as `bridge/catalog.ts` builds its own, natives added. | Test: 244 tokens on 22 chains; USDC on Arbitrum resolves; a token outside the list does not. |
| C2 | The reserve list | `moneyMarket/reserves.ts`: `mmReserves` cached 30 s (`TtlCache`), joined to chain tokens by `vault`; `vaultShares` cached with it; the `action` filter (`supply`: not frozen, not paused, under its cap; `borrow`: borrowing on, liquidity above zero). A reserve with no token in the catalog is `readOnly`. | Tests for the join, the two filters and the read-only mark, with `sodax.ts` mocked. |
| C3 | The position | `moneyMarket/position.ts`: `hubWalletOf(chain, address)` → `mmUserSummary` → rows above a cent, health factor, available to borrow. A pure `healthFactorAfter(summary, reserves, change)` for group E (`largestSafe` was cut, 2026-12-07). | Tests: no position; supply only (health factor `null`); with debt; `healthFactorAfter` against hand-worked numbers, with and without an e-mode. |
| C4 | `sodax_mm_markets` | `tools/moneyMarket.ts`, args `chain?`, `token?`, `action?`. Per reserve the figures; per chain what can be supplied from it and paid out to it now (the smaller of the vault's share and the rate limit). | Tool test with mocked services; the decision names the next tool. |
| C5 | `sodax_mm_position` | Args `address`, `chain` (required). Says that a position belongs to the chain it was supplied from. | Tool test; a real borrower's numbers equal the SDK's own read (a read-only run). |

## D · Follow (wave 2)

| # | Task | How | Output |
| --- | --- | --- | --- |
| D1 | The last hop moves | `shared/lastHop.ts`: `arrival` out of `bridge/track.ts`, taking `{ id, dstChainKey }`. Nothing else changes in the bridge. | The bridge's track tests pass with import edits only. |
| D2 | The pool's events | `moneyMarket/events.ts`: the four topics as constants, each with its Aave signature in a comment; `poolEvent(receipt, action, hubWallet)`. | A test hashes each signature with viem and compares; one test per action on a recorded hub receipt. |
| D3 | The record | `moneyMarket/records.ts`: `Records<MmRecord>("moneyMarket")`, the sign window and keep times as the bridge has. | Test: a record round-trips; another key gets `key_mismatch`. |
| D4 | The follow | `moneyMarket/track.ts`: a `Followed<MmRecord, RelayPacket>`: `status` from `getRelayTransactionPackets` (the packet to the hub; `null` on the relay's 404), `submit` with `submitRelayTx` (`data` when `adapter.commitsHash`), `mark` the payload, `toState` the table in `plan.md` §States. | One unit test per row of the states table, relay and receipt stubbed. |
| D5 | `hub_refused` | On `executed` without the pool's event: `needs_support / hub_refused`, the operator alerted once, the hub wallet's balance of the asset in the result. A borrow or withdraw then goes through `lastHop`. | Tests for both; the alert fires once across repeated calls. |

Stop sign for D4: the relay's 404 body for "no packet yet" and for a bad chain id cannot be told apart → report it.

## E · Prepare (wave 3)

| # | Task | How | Output |
| --- | --- | --- | --- |
| E1 | Sources | `moneyMarket/sources.ts`: a family × action table, EVM spokes on, the rest off, Sonic refused by `source.kind === "hub"`; the refusal text names the chains that work. Payout chains: EVM spokes. | Test over the table. |
| E2 | The guards | `moneyMarket/guards.ts`: guards 1 to 5 of `plan.md` as functions that throw an `ActionError` with the reason in words and the fix (the largest amount that passes, where a figure gives one; other payout chains are left to `sodax_mm_markets`). | One test per refusal: frozen, paused, borrowing off, cap, liquidity, vault not supported, no room, payout chain short, rate limit, balance, nothing supplied, no debt, health factor under 1. |
| E3 | Supply | `prepareSupply`: guards, `mmPayload`, `simulateMmDeposit`, the allowance read, the approve through the existing `approveTxs` / `approvesExactly` with the spender pinned to the asset manager, the deposit step, the record. | Test: with and without an approve; the step's `to` is the packaged asset manager; a simulation `false` is "the hub refused it". |
| E4 | Withdraw | `prepareWithdraw`: the supplied amount (`"max"` is that amount), the payout checks, health factor before and after, `checkRecipient`, `adapter.message({ kind: "withdraw" })`. | Tests: same chain, another chain, `"max"`, a health factor under 1.5 sets `confirm`. |
| E5 | Borrow | `prepareBorrow`: as a withdraw, with the borrow guards; no `"max"`; bnUSD refused by name. | Tests, the bnUSD refusal included. |
| E6 | Repay | `prepareRepay`: the supply plan with the repay payload; the debt read first; `"max"` is the debt as read; above the debt is refused. | Tests: `"max"`, over the debt, no debt. |
| E7 | The warn line | Under 1.5 after a borrow or withdraw the result carries `confirm` with both health factors; the wallet send carries the `low_health_factor` warning (the ask-first round trip was cut, 2026-12-07). | Test at 1.49 and 1.51. |

## F · Tools and what an agent reads (wave 4)

| # | Task | How | Output |
| --- | --- | --- | --- |
| F1 | Four prepare tools | `tools/moneyMarket.ts`: `sodax_mm_{supply,withdraw,borrow,repay}_prepare`, args as `plan.md` §Tools, annotations as the leverage tools'. | Tool tests; the snapshot lists seven `sodax_mm_*` tools. |
| F2 | `sodax_mm_submit_and_track` | Args `txHash`, `actionId`. | Tool test over the fixtures of D4. |
| F3 | Decisions | `decisions/moneyMarket.ts`: a sentence and a `nextAction` for every result and state; `PRODUCT_TOOLS.moneyMarket` (`field: "actionId"`). | `nextActionChecks` cover the product: every result has a next action that names a real tool and real arguments. |
| F4 | Errors | A next action for every refusal of E2; a new code only where no existing one fits. | The error-decision tests list them. |
| F5 | Words | The toolset's instructions text in `server.ts`, README section, `public/next-action.md`, the env flag in the config docs. | `pnpm check:docs` passes. |
| F6 | The e2e script | `scripts/e2e/moneyMarketCanary.ts` + `e2e:money-market`, as `leverageCanary.ts`: it prepares and tracks; the wallet that signs is the operator's own. | `tsc --noEmit -p scripts` passes. Not run by an agent. |

## G · Closing (wave 5, the lead)

| # | Task | How | Output |
| --- | --- | --- | --- |
| G1 | Gates | lint, checkTs, vitest, build, on the whole worktree after each wave. | All four pass; the numbers in the report. |
| G2 | Review | `/simplify`, then `/code-review`; fix only what this diff caused. | Findings fixed or answered. |
| G3 | Canary | With the user's wallet, on canary: supply about 1 USDC from Arbitrum; withdraw it; then supply, borrow a little, repay `"max"`, withdraw. | Each tracked to `delivered / confirmed`; the dust after `"max"` measured and written into the tool's description. Settles the open points of `plan.md` §Not proven. |
| G4 | Hand-over | Update issue #166's criteria (vault share, rate limit, `action`, `for: moneyMarket`); the PR; the hub docs PR (repo card, an `IF-nn` row for the relay). | Only on the user's word. |

## H · Non-EVM families (added 2026-12-07 on the user's word, after wave 4)

One agent, after the cleanup pass. Solana, Sui, Stellar, NEAR, Injective.

| # | Task | How | Output |
| --- | --- | --- | --- |
| H1 | Sources on | The five rows of `sources.ts`, per action, only where H2 to H5 hold. | The table, with a reason beside any cell left off. |
| H2 | Supply, repay | `buildNonEvmDeposit` to the hub wallet with the payload, through the family's own check and `finish`; the step kind is `supply` or `repay`. No allowance step. | A test per family; the bridge's non-EVM tests unchanged. |
| H3 | Borrow, withdraw | `adapter.message`, as a swap cancel from those chains sends one today. | A test per family. |
| H4 | Simulation | `simulateMmDeposit` / `simulateMmMessage` with each family's address and token encoding. | A read-only live run per family: a small supply `true`, a borrow by an empty wallet `false`. |
| H5 | Payout to non-EVM | The vault's held amount is required; the rate limit has no figure there and the result says it is not checked; `toAddress` required when the families differ; the recipient's readiness (Stellar trustline, account exists). | Golden payloads for a payout to Solana and to Stellar; tests with and without `toAddress`. |
| H6 | The record's own transaction | `belongs` on the follow: the relay packet's `dst_address` is the hub wallet and its `payload` carries the record's. For EVM too. | Tests; what a real packet looks like, in the report. |
| H7 | Words | Descriptions, decisions (`SIGN_NON_EVM_TX`), instructions, README. | The contract checks pass for non-EVM results. |

Not proven by H: one real transaction per family (G3 grows by five canaries).

## Later stages, each its own small PR

| Stage | What it needs first |
| --- | --- |
| Sonic | A hub-side simulation; the spender is the user's router; `checkSent` takes a calldata mark for this product on the hub. |
| `sodax_mm_history` | The explorer's messages by hub wallet; shown, never used to decide. |
| Recover | `RecoveryService.withdrawHubAsset` raw is a message: a `sodax_mm_recover_prepare` on the same plan. |

## Stop signs for the whole work

- A step that needs `viem` at runtime, or a new dependency.
- A guard that passes in the unit tests and cannot be shown on a canary.
- The deposit's `Message` log does not carry the payload, or the simulation passes and the hub run does not.
