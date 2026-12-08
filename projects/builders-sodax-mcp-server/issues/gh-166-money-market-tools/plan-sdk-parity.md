---
type: plan
repo: builders-sodax-mcp-server
github: 166
status: Active
updated: 2026-12-07
related_issues: [162, 166]
---

# Money market: every action and network the SDK supports

User, 2026-12-07: "mcp phải đủ hết chức năng, network mà sdk hỗ trợ" (the MCP must cover every money market
action and network the SDK supports). This widens `plan-parity.md` (the demo) to the SDK itself. Sources read:
sodax-sdks `@sdks@2.3.0-rc.4` (pinned), `@sdks@2.4.0` (npm `latest`), `origin/main` 1c58ed13, the demo's
`apps/demo/src/components/mm` on main, and the MCP at PR #167 head 28318db.

## Networks (`moneyMarketSupportedTokens`)

| Chains | SDK | MCP at 28318db | What it takes |
| --- | --- | --- | --- |
| EVM spokes (Ethereum, Arbitrum, Base, Optimism, Polygon, BSC, Avalanche, HyperEVM, Lightlink, Redbelly, Kaia, Hedera, Robinhood) | pin | all four actions | done |
| Solana, Stellar, NEAR, Injective | pin | all four | done |
| Sui | pin | withdraw, borrow | supply/repay: the deposit calls a package only the chain names (`plan-parity.md` item 6) |
| Sonic (hub) | pin | none | `plan-parity.md` item 7, planned |
| ICON | pin | none, dropped (user, 2026-12-07: "bỏ ICON luôn") | no ICON source adapter in the MCP (swaps don't have one either) |
| Stacks | pin | none | no Stacks source adapter |
| Bitcoin | pin | none, dropped (user, 2026-12-07) | TRADING mode only: Radfi access token per user (`ensureRadfiAccessToken`) and Bound co-signs; raw deposit returns a PSBT that Bound must co-sign. The server would carry a user credential |
| Tron, XRP, Monad, TON, Zcash, Cardano | 2.4.0 and main only | none, not in this issue (user, 2026-12-07: no SDK bump for MPC) | SDK bump; MPC relay (no packet on the intent relay: `spoke.settle` inbound/outbound, `trackingId`); `MpcRelayPayoutMinimums`; one adapter per family (Monad is EVM but settles on the MPC relay) |

2.4.0 and main also add tokens on existing chains (BSC ADA, NEAR ZEC, `sodaZECv2` → `sodaZEC`).

## Actions and options

| Feature | SDK / demo | MCP | Gap |
| --- | --- | --- | --- |
| Supply, repay from chain A into the position of chain B | `dstChainKey`/`dstAddress` on supply and repay: `toHubWallet` = hub wallet of (dst, dstAddress), `build*Data(..., toHubWallet)`; demo `SupplyModal.tsx:115`, `RepayModal.tsx:136` | same chain only | **missing**; plan.md listed "supplying or repaying for another wallet" as out, `plan-parity.md` missed it |
| Withdraw, borrow to another chain | yes | yes (`toChain`, `toAddress`) | none |
| NEAR storage for a payout | demo `useNearStorageGate` with the destination NEAR wallet, from any source | only when signed on NEAR; refused otherwise | from another family |
| MPC payout minimum | `getUnmetMpcPayoutMinimum` (2.4.0) | n/a until MPC chains | comes with the MPC stage |
| Max figures | demo keeps 1% under (`MAX_BORROW_SAFETY_MARGIN`, `MAX_WITHDRAW_SAFETY_MARGIN`) | exact, at health factor 1 | a max at the edge can be refused on the hub (nothing moves) |
| Minimum borrow | demo `MIN_BORROW_USD = 1` (UI constant) | none | UI rule, not the SDK's |
| E-mode, collateral switch | not in demo or `MoneyMarketService` actions | none | none |

## Order (proposed)

1. In PR #167 (pinned SDK): cross-chain supply and repay; Sonic as a source (`plan-parity.md` §Sonic); NEAR
   registration from another family if the step can go to the destination wallet.
2. MPC relay chains: not in this issue. User, 2026-12-07: "không cần bump sdk để hỗ trợ mpc đâu". The pinned
   2.3.0-rc.4 lists none of them for the money market, so they stay with `task-mpc-relay-chains` (ADR 0001 gates).
4. Stacks: one adapter. ICON dropped (user, 2026-12-07).
5. Bitcoin: dropped (user, 2026-12-07: "bỏ feature bitcoin"). TRADING mode needs the user's Radfi session through the server.
6. Sui supply/repay: needs a second source for the asset manager's package id.
