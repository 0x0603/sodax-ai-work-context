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
