---
type: process
repo: builders-sodax-mcp-server
github: 166
updated: 2026-12-08
---

# Money market tools · process

## 2026-12-07 (machine 2): SDK parity, stage 1 started

- Worktree `builders-sodax-mcp-server-wt-166` made on this machine from `origin/feat/166-money-market-tools`
  (28318db). Node 24 (`~/.nvm/versions/node/v24.22.1`), `corepack pnpm install --frozen-lockfile`.
- Demo and SDK read against the MCP (`plan-sdk-parity.md`). The gap `plan-parity.md` missed: the demo's supply and
  repay take `dstChainKey`/`dstAddress` (`SupplyModal.tsx:115`, `RepayModal.tsx:136`); the pinned SDK's
  `createSupplyIntent` deposits to the sender's hub wallet (`to: fromHubWallet`) with
  `buildSupplyData(src, token, amount, toHubWallet)`, so the pool's `Supply` names the target as `onBehalfOf`
  (`Repay` as `user`).
- User decisions: cover every action and network the SDK supports; Bitcoin dropped; ICON dropped.
- Built, uncommitted: supply and repay take `toChain`/`toAddress`. `positionTarget` in `prepare.ts` (only chains a
  withdraw starts from here: `positionChains()` in `sources.ts`; `recipientOf` rules; the target family's
  `checkSender`); the payload is built for the target's hub wallet, the deposit and simulation stay on the sender's;
  `MmRecord.position` keeps the target, and `hasPoolEvent` in `track.ts` matches its hub wallet. Quote, confirm
  summary (`position`), decisions, tool args and descriptions, server instructions, README.
- Tests: prepare (Base position from Arbitrum, another address on the same chain, own position named, toAddress
  needed across families, burn and 0x NEAR owner refused, Sonic refused with the chains offered), track (event for
  the position's hub wallet, not the sender's), decisions (words, confirm `position`, `own_address_other_chain`).
  Reverting either fix fails 4 of them. Gates: lint, checkTs, 9,672 tests, build, `check:docs`.
- Hub PR #191 card fixed locally in `sodax-command-center.worktrees/builders-mcp-money-market` (bnUSD all four,
  NEAR storage step, borrow partner fee; index regenerated with the hub `.venv`), not committed.

## 2026-12-07/08 (machine 2): overnight mission

The user pasted an autonomous mission prompt and left. State files in `agent-work/`. Done: T1 cross-chain supply/
repay, T2 Sonic source and payout, T3 deferred (D6), T4 agent features (position without chain, targetHealthFactor,
drop to liquidation, supply "max"; D8/D9 cuts), review of T1+T2 by an agent and its fixes. Mid-mission the user added
review rules (reuse across swap/bridge, SDK first, few branches, prove from SDK/chain): the resumed reviewer found the
Sonic deposit re-encoded the SDK with viem, a devDependency, which broke the Docker prod install; now the SDK's own
`spoke.deposit` builds every deposit. Dead end: a per-reserve liquidation price (no SDK helper, branchy). Every
change revert-checked with a scratchpad script.

## 2026-12-08 (machine 2): mission end

Blind reviews A and B and the blind agent test adjudicated (verdicts in `agent-work/REVIEWS/`). Fixed: cap figures
that looped (the pool checks caps against a total that grows with interest), hub wallets of other chains as targets,
NEAR names nobody holds as owners, the Sonic deposit's target, `chainsRead` and all-unread, markets supply room and
null rows, texts. Deferred: D14-D19. Dead end: offering the smallest bound in one refusal (guards throw, D14). Live
read-only regression through a local server passed; every fix revert-checked. Final report in `agent-work/`.

## 2026-12-08 (machine 2): dual review of 3704fdc

The user asked for a dual review, then a check of the results. Two blind reviewers (A correctness, B design), every
finding verified in code and SDK source, then fixed in the worktree without committing. Live checks with scratch
contract tests (removed): bnUSD debt reserve state, NEAR rate limit (USDC 30,000, unknown token null), NEAR missing
name refused through the swap quote. Gates: lint, checkTs, 9,753 tests, build, check:docs; contract 36/37 (bridge
catalog drift on bridge-api, not this PR). Findings and fixes: `review-dual-2026-12-08.md`.

## 2026-12-08: reuse refactor across products (`cf7adc8`)

The user asked for more shared helpers, reading swap, bridge, leverage and money market side by side. Three scan
agents, each finding read in code before it was taken. Shared: the wallet send and its confirm (`walletSend`,
`legOf`, `approveField`), `HINTS`, `idArg`, `BATCH_TX_HASH`, `HUB_ACCOUNT`; `keepMs`, `putForSigning`, `Records.own`,
`keptSourceOf`, `relayIdOf`; `withApproves` (bridge passes `batchable: false` from Sonic); `checkNotBurnAddress`, and
the bridge uses `resolveAddresses`. Biome `noUnusedImports` on; its autofix removes a file's header comment with the
first import, so check `git diff` for lost comments after running it. Text changes: money market's burn refusal uses
the shared text; leverage's `txHash` names the batch hash. Not taken: reserves cache on `TtlCache.shared` (needs a
WeakMap, not simpler), a shared chains-of-address helper (changes leverage's checks and texts), a shared relay
packet read (different timeouts and refusals), rebuilding the swap deposit with `buildMmDeposit` (bytes unconfirmed,
swap path), dropping `SUPPORT.hub_refused` (the shared `NeedsSupport` type needs it). Revert-checked: id article,
leverage batch hash, bridge no batch from Sonic.

## 2026-12-08 (machine 2): review of the follow-ups

The user asked to look over what the other session pushed after `3704fdc`. That session had merged the base inside
`wt-166` meanwhile, so nothing was touched there. Reviewed `765ffe5`, `af49f4c`, `40a05ac` (remerge-diff) and
`a6fefa5` in a separate worktree: sound, CI green.

- Proven live for the record: bnUSD figures as the SDK gives them (`supplied` 253,777 against 8,055 from the aToken,
  `borrowCap` 2.5e23).
- Read in the SDK: Sui's package id is `latest_package_id` from the config object, read through the RPC alone.
- The user asked whether a failed NEAR storage read should hide a missing account. The agent retries in 30 s and
  gets `INVALID_ADDRESS`, so it is harmless. Awaiting the account read first fixes it without a new branch.
  - Done in `wt-166-near` with a test that fails on the old code. Moved to `cf7adc8` (the two files unchanged),
    gates green, uncommitted.

Notes: `review-followup-2026-12-08.md`.

## 2026-12-08: NEAR account-first fix (`4719758`)

The follow-up review's uncommitted fix (`readRecipient` awaited the storage read and the account together, so a
failed storage read hid "nobody holds that name") applied cleanly on `cf7adc8`. Its test fails on the old code and
passes with the fix; 11,444 tests. Pushed on the user's word; `wt-166-near` removed (its two files matched the commit).

## 2026-12-08: /code-review of `4719758`

Review findings checked against the code and the SDK at `@sdks@2.3.0-rc.4`. Fixes are in `wt-166`; the
tests fail with each fix reverted, and there are 11,447 tests. Committed as `9ce8de6` on 2026-12-09, not pushed. Notes: `review-codereview-2026-12-08.md`.

## 2026-12-09: agent test fixes

Fixes 1, 3 and 2 from `agent-test-2026-12-09.md` built in `wt-166` on top of `9ce8de6`, uncommitted: 11,462 tests,
each new one failing with its fix reverted; Docker re-run green. Docker found one more: Solana v1 transactions
(JSON-RPC -32015) read as `CHAIN_UNAVAILABLE`, now `no_log`, as the relay reads v0 only.

Whole-diff review the same day (own, independent agent, offline suite vs HEAD) found 4 regressions from the fixes:
Solana cancel taking an unread second hash, a unit test reaching Solana mainnet, the leverage hub wallet check
racing the build, EVM-only wording shown for Solana. All fixed, 11,464 tests, Docker re-run green
(`agent-test-2026-12-09.md` "Review of the fixes").

Pushed: `9ce8de6` and `46e5110`, merged with 24 commits another session had pushed (conflicts only where both sides
edited one line: README scope, the tool descriptions' constants, `ready()` keeping both `poolReserve` and
`logRelayData`); merge `6512bf9`, 11,490 tests. PR #167 body updated for the three fixes and the Base runs.

