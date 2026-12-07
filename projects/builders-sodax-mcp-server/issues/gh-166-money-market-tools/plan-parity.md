---
type: plan
repo: builders-sodax-mcp-server
github: 166
status: Active
updated: 2026-12-07
---

# Demo parity, in PR #167

The user asked on 2026-12-07 for the MCP to do everything the sodax-sdks demo's money market page does, in this PR
("tôi muốn PR này hoàn thành phần money market luôn"). Demo read at sodax-sdks `origin/main` d32acbb0.

## Items, in build order

| # | Item | Approach (verified) | State |
| - | ---- | ------------------- | ----- |
| 1 | Max figures | Restore cut 3 (`largestSafe`, health factor refusal with `maxAmount`). Position rows get `maxWithdraw`; the position lists `maxBorrow` per borrowable reserve. Demo formulas: `SupplyAssetsListItem.tsx:97-128` (min(supplied, excess collateral ÷ LT ÷ price)), `BorrowModal.tsx:131-175` (min(availableBorrowsUSD ÷ price, liquidity, cap − debt)). The guards already compute each bound. | done |
| 2 | bnUSD, all four actions | SDK `getReservesData` merges the debt reserve into the vault reserve: `availableLiquidity` = facilitator cap − level (mint room), `borrowCap` = facilitator cap in base units (the formatter scales it again), `totalLiquidity` = mint room + debt (not the vault's supply). Fix in the MCP: borrow cap null (mint room bounds it), real supply = vault reserve aToken `totalSupply`, withdraw liquidity = bnUSD vault balance of that aToken. `build*Data` already handle bnUSD; track matches the pool event by hub wallet only. Live read 2026-12-07: mint room 96,792, debt 156,977. | done |
| 3 | Partner fee on borrow | The connection's partner fee, as swap, bridge and leverage take it. `buildBorrowData` reads `this.partnerFee`: call it on `Object.create(moneyMarket, { partnerFee })`. The payout is the amount less the fee; the confirm summary carries `partnerFee`. | done |
| 4 | Explorer link | `sodaxScanUrl` in the track result: `sodaxscan.com/messages/search?value=<txHash>`, the demo's no-API link. | done |
| 5 | NEAR storage | SDK `NearSpokeService.registerStorage({ raw: true })` builds `storage_deposit` (0.00125 NEAR), signer = the recipient. A first step on NEAR before the message, instead of `DESTINATION_NOT_READY`. `wallet_send` has one chain, so the step is added only where the action is signed on NEAR (that wallet pays the bond for the recipient); from another family the refusal stays. Step kind `register`. | done |
| 6 | Sui supply/repay | Live `latest_package_id` (2026-12-07) is `0xe5f0…`, none of C-03's three ids; the SODAX API config and the SDK name only the original `0xa17a…`. No second source for the target, so pinning rots and a chain-only read is what the swap path refuses. | left off (decided) |
| 7 | Sonic as a source | See "Sonic as a source" below. | planned, waiting on the user's word |

## Left out, decided

- **Bitcoin:** the demo goes through a Bound Exchange trading wallet with a sign-in session per user; holding that
  session is a credential, against "SODAX never holds wallets".
- **Stacks, ICON:** no source adapter for either family in the MCP (swaps don't have them either); a new family is
  its own issue. ICON only has legacy bnUSD.
- **E-mode, collateral switch:** not in the demo.

## Sonic as a source (item 7), planned 2026-12-07

Verified first:

- **Atomic.** From Sonic the wallet calls `walletRouter.route(calls)` itself; the hub wallet runs the calls in
  that same transaction. Read-only `eth_call` to the public Sonic RPC (2026-12-07): a `route` whose one call fails
  reverts with "External call failed". So a refusal moves nothing, unlike a spoke, where a deposit lands and the
  hub wallet keeps it (`hub_refused`). The SDK has no hub simulation; an `eth_call` of the route is one.
- **SDK builds.** Withdraw and borrow: `SonicSpokeService.sendMessage({raw})` is `route(call list)`, already checked
  by `routesCalls` in `shared/sources/evm.ts`. Supply and repay: `SonicSpokeService.deposit({raw})` is
  `route([transferFrom(user, hubWallet, amount) | wrap for native S, ...call list])`. The approve's spender is
  the user's hub wallet (`getUserRouter`), as the SDK's own allowance check says, not an asset manager.
- **Relay.** No packet to the hub. A payout to another chain is relayed from the Sonic transaction itself: the
  SDK submits it with the same `relayData` (`{ address: hubWallet, payload }`) and waits for that packet.

Build:

1. `mmSourceFor`: let the hub source through, all four actions. `payoutChains()` lists spokes only, so Sonic joins
   the payout chains too (a Sonic position's withdraw or borrow is paid out there by default); check `payoutRoom`
   for it (the vault's share, no rate limit). The position decision then stops naming Sonic as a chain no prepare
   takes (review nit, 2026-12-07).
2. Supply and repay: a hub deposit builder over the SDK's Sonic deposit, checked as above. The approve goes to the
   hub wallet; approve and route can be a batch as on a spoke.
3. Simulation: `eth_call` of the route from the user's address, in place of `simulateMmDeposit`/`simulateMmMessage`.
   A supply or a repay whose approve isn't mined can't be called (its pull fails), so it isn't simulated: it is
   atomic, and the existing reverted answer (`INVALID_TX_HASH`, "moved nothing") covers a refusal.
4. Track: the hub source gets its own status. The row is the transaction's receipt on Sonic, and the mark is the
   step's calldata (bridge's `depositCalldata` pattern, a new optional field on the record). Then the pool event
   (`hasPoolEvent`) ends a supply, a repay and a payout on Sonic. A payout elsewhere submits the transaction to
   the relay once, then follows the last hop (`arrival`).
5. Tests: a real Sonic money market receipt for `hasPoolEvent`; prepare from Sonic for the four actions; track
   from Sonic (Sonic payout, spoke payout, reverted).

Left out: nothing new. A batch from a smart account that isn't the user's EOA has another hub wallet, and the same is
true on every spoke today.

