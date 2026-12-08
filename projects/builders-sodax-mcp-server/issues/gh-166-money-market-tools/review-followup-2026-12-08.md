---
type: review
repo: builders-sodax-mcp-server
github: 166
pr: 167
tags: [review, money-market, sui, bnusd, near, merge]
updated: 2026-12-08
---

# PR #167 · review of the dual-review follow-ups (2026-12-08)

The user asked machine 2 to look over what the other session pushed after `3704fdc`. Reviewed:

- `765ffe5`, dual-review fixes;
- `af49f4c`, SDK as-is and Sui supply/repay;
- the merge `40a05ac` with `git show --remerge-diff`;
- `a6fefa5`.

The review ran in a separate detached worktree, never in `wt-166`, which the other session was using. CI at
`a6fefa5`: Build and Test, Docker build, green.

## Verified sound

- **Merge:** 8 conflicts resolved keeping both sides.
  - `alertOperator` became async in the base, and every caller that reads its result now awaits it (`follow.ts`,
    mm `track.ts`). `actionTool.ts` fires it with `void` and reads nothing.
- **Shared code:** `chainRead` replaces mm `reading`. A bare error still becomes `CHAIN_UNAVAILABLE`, because
  `bounded` throws bare errors; an `ActionError` raised inside now stands.
- **Refactors:**
  - `checkSenderAddress` takes `(product, field)`;
  - `withNatives` is shared, and gives the same set the bridge's own did;
  - `TtlCache.shared` single-flights reads; an infinite TTL never expires.
- **Recipient checks:** `checkAccountExists` runs for every product. Every caller names the field `toAddress`.
- **Sui `callsPinned`:** `apiTarget` returns `""` rather than `undefined`, so a swap or bridge whose API build names
  no target is still refused. Solana ignores `expected`.
- **Money market guards:**
  - `mostOut` cuts figures to the fewest decimals among the reserve's tokens;
  - a repay is checked against the debt before the vault's room;
  - a debt-free withdraw passes when the reserve has no price.

## Consequences of the user's decisions (recorded, not re-asked)

The user ruled "SDK as-is, Sui on, trusting the SDK" (see `review-dual-2026-12-08.md`, last section). What that
means, proven:

- **Sui deposit package.**
  - The SDK's `fetchLatestPackageId` reads `latest_package_id` from the asset manager config object
    (`spokeChainConfig.sui.addresses.assetManagerConfigId`) through the RPC.
  - `callsPinned` now checks only two things: the call ends in `::asset_manager::transfer`, and it is given the
    packaged state objects. A package with another id can take those same objects, so a lying Sui RPC could have the
    user sign a call into another package.
  - Swap and bridge keep the cross-check against the API's build.
  - Hardening, if ever wanted: read the id from two independent RPCs, or pin the known package ids.
- **bnUSD figures.** Live `sodax_mm_markets {"token":"bnUSD"}` at `3704fdc` against `a6fefa5`:

  | Field | `3704fdc` | `a6fefa5` |
  | --- | --- | --- |
  | `supplied` | 8,055.26 (the vault reserve's aToken) | 253,777.04 (liquidity plus debt) |
  | `borrowCap` | `null` | `252881000000000000000000` (base units scaled twice) |

  - `liquidity` is 96,792.56 in both.
  - Effect on the guards is small:
    - the supply cap room is stricter (2M - 253k);
    - a borrow is still bounded by what can be minted;
    - a withdraw is bounded by the user's own supply and, wrongly, by the mint room (found by `/code-review` of
      `220790e`; see `brief.md`).
  - The agent does show the wrong figures to the user. Tracked by gosodax/sodax-sdks#739, and #738 for e-modes.

## Fixed here, uncommitted

- **What was wrong:** `readRecipient` read storage and the account with `Promise.all`. A failed storage read could
  win over a definitive "nobody holds that name". The agent then retried after 30 s
  (`UPSTREAM_UNAVAILABLE` is in `RETRYABLE_CODES`), and only the retry gave `INVALID_ADDRESS`.
  - The SDK's `isStorageRegistered` (`storage_balance_of`) does not fail for a missing account. So this needs one of
    two parallel reads to the same RPC to fail.
- **The fix:** both reads still start together, and the account is awaited first. This is the same pattern as mm
  prepare: no new branch, no added latency.
- **Test:** the storage read fails and the account read answers last. It passes with the fix and fails with the old
  code in place.
- **Gates:** lint, checkTs, 11,439 tests on `2364a5a`. The worktree was then moved to `cf7adc8`, where the two
  files are unchanged: 11,444 tests.
- **Where it lives:** worktree `builders-sodax-mcp-server-wt-166-near`, detached at `cf7adc8`. Patch:
  `patch-near-account-first.patch`. It applies to swap, bridge, leverage and money market (shared
  `destination.ts`). Applied and pushed as `4719758` on the user's word (2026-12-08), test revert-checked; the
  `wt-166-near` worktree is removed.

## Noted for later

- `765ffe5` dropped `MmRecord.amount` as unread. D16 (a repay larger than the debt leaves the rest in the hub
  wallet) needs it back, or the amount read from the payload.
- Still open:
  - D14, D16, D18, D19 (`agent-work/DECISIONS.md`);
  - Stacks (D12), NEAR storage when signed elsewhere (D6), `createSupplyIntent`/`createRepayIntent` (D13);
  - the EVM rate limit read against sodax-sdks#674;
  - real-transaction canaries before the flag goes on.
