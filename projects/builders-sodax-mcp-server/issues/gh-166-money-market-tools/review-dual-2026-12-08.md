---
type: review
repo: builders-sodax-mcp-server
github: 166
pr: 167
tags: [review, money-market, near, bnusd, rate-limit, refactor]
updated: 2026-12-08
---

# PR #167 · dual review and fixes (2026-12-08)

Two blind reviews (A: correctness and security, B: design, reuse and branches) of PR #167 at `3704fdc`, then every
finding checked against the code and the SDK 2.3.0-rc.4 source. Fixes are in worktree
`builders-sodax-mcp-server-wt-166`, pushed as `765ffe5` (43 files, one new test file
`src/services/shared/destination.test.ts`); PR body updated.

## Verified and fixed

Every fix has a test that fails with the fix reverted.

| Id | Finding | Fix |
| -- | ------- | --- |
| A#1 | A NEAR payout could go to a name nobody holds; storage registration and native NEAR never check it | `checkAccountExists` in `shared/destination.ts`, run by `readRecipient` for every product; implicit accounts (64 hex, 0x + 40 hex) pass without a read |
| A#2, B#1 | `max*` figures shown with 18 vault decimals | `mostOut` cuts to the fewest decimals of the reserve's tokens |
| A#3 | A debt-free withdraw with no price was refused | `partsAfter` returns early with no debt |
| A#5 | A bnUSD borrow checked the vault reserve's flags; the SDK checks the debt reserve (`MoneyMarketService.ts:893`) | `MmReserve.debtState` read with `getReserveData(bnUSD)` bits 56/57/58/60; `shutBy` uses it for borrow and repay. Live: debt reserve active, not frozen |
| A#6 | NEAR's rate limit was never read | `nearRateLimit` in `sodax.ts`: `get_rate_limit` on `rate-limit.sodax.near`, u128 parsed from source digits (the SDK's `getRateLimit` goes through floats, and returns zeros for no config). Per-family table `RATE_LIMIT_READS`; `rateLimitReadable` uses `readsRateLimit`. Live: USDC 30,000 / 2.78 per s, unknown token null |
| A#7 | Repay checked the vault room before the debt | Debt check first |
| B#13 | Analytics had no `dst_chain` for mm payouts | `SwapOutput.receive.chain.key` |
| B#2 | Sender check copied per product; bridge refusal said "Swaps" | `checkSender(address, product, field)`, `checkSenderAddress` used by bridge and mm |
| B#3 | `as unknown` cast on packaged tokens | typed `Record<string, readonly XToken[]>` |
| B#4 | Deposit builders forked | `buildDeposit` + `builtDeposit` in `nonEvm.ts`, swap and mm share them |
| B#5 | `withNatives` twice | `shared/tokens.ts` |
| B#6 | mm `reading` duplicated `chainRead` | `chainRead` passes an ActionError through, adds `chainKey` |
| B#8 | Reserve state rules written twice | `shutBy` used by `checkReserve` and `reserveRoom` |
| B#9 | Hand-rolled caches | `TtlCache.shared` (single-flight, `keep`) |
| B#12 | Record fields nobody reads (`reserve`, `amount`, `dstAddress`) | Dropped; tests assert the recipient through the payload |
| B#14 | Track tool names in three places | `PRODUCT_TOOLS.track` from `TRACK_TOOL` |
| B#16 | `mmPayload` overloads with a runtime `in` check | `mmInPayload`, `mmOutPayload` |

## Not adopted

- A#4: conflicts with D15; the wallet refuses at broadcast.
- B#7 (nine Sonic forks): a latency trade-off, the user's call.
- B#10 (mm SDK code in `sodax.ts`): bridge keeps its SDK calls there too; moving 600 lines now only grows the
  conflict with the base.
- B#11: the existing loops already cover every read.
- B#15 (send-the-steps text): touches `decisions/common.ts`, which conflicts with the base. Do it after the merge.
- B#17: the four input aliases document each tool; `checkMmSource` is kept for tests.
- B#18 (track loader): the same shape is in bridge; a shared helper is a cross-product change for its own PR.
- B#19: the SDK numbers reserves by its own list (`originalId`), worked around in `readReserves`; worth an SDK
  issue, not filed (needs the user's word).
- `recipientOf` stays: its same-chain default differs from `resolveAddresses`.

## Gates (2026-12-08)

lint, checkTs, 9,753 tests, build, check:docs pass. Contract tests 36/37: `bridge/catalog.contract.test.ts` fails on
live drift (bridge-api lists xrp 50, tron, ton, monad, sonic 2 each, cardano, zcash 1 that SDK rc.4 does not
package); unrelated to this PR. The NEAR-recipient case in `swapQuote.contract.test.ts` was split: a missing name is
now INVALID_ADDRESS. The repo has no `docs/kb/`.

## Hub

PR #191: two card gotchas, a NEAR name nobody holds and the SDK's NEAR `getRateLimit` (floats, zeros for no limit),
`efe9bc1`; IF-36 lists NEAR's `get_rate_limit` view, `7c50ca8`. Body updated.

## Left

- PR #167 is CONFLICTING with `feat/162-leverage-yield-tools` (7 files). A merge or rebase is the user's call.
  After it, adopt the base's resend wording, `alerted` and the sentTx byte-boundary mark in the mm paths, then B#15.

## Follow-up: SDK as-is (user decision, 2026-12-08)

The user ruled: no local fix of SDK behavior, everything through the SDK, SDK bugs fixed in the SDK; and Sui
supply/repay on, trusting the SDK. Pushed as `af49f4c` (#167) and `81a21d4` (hub #191), PR bodies updated:

- Removed: the pool-list renumbering (B#19), the bnUSD vault reserve reads (`withdrawable`, supply), `debtState`
  (A#5), the borrow cap override, and the NEAR rate limit reader (A#6). The SDK itself plans to drop its rate-limit
  API and config (gosodax/sodax-sdks#674).
- Filed: gosodax/sodax-sdks#738 (e-mode flags on the wrong reserve: 38 of 42 misnumbered, 12 with wrong flags, live)
  and #739 (merged bnUSD reserve: vault flags, mint cap as liquidity, borrow cap in base units). Both type Bug, on
  the gosodax board.
- Sui: supply and repay on; `callsPinned` takes the SDK's package when no API build names one (`apiTarget` keeps a
  swap or bridge whose API build names nothing refused). `sources.ts` lost its per-family action table: one
  `mmChains()` list.
- Gates: lint, checkTs, 9,745 tests, build, check:docs. Contract: Swaps API flaky (UPSTREAM_UNAVAILABLE), bridge
  catalog drift as before.
- Hub PR #191: card (SDK figures gotcha points at #738/#739, NEAR rate limit gotcha gone, Sui in the chains) and IF-36.
- Open question for the user: the EVM rate limit read (own ABI, the SDK has none and is removing its API).

