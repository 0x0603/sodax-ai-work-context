---
type: plan
repo: builders-sodax-mcp-server
github: 166
updated: 2026-12-07
related_issues: [162, 147, 119, 79]
tags: [money-market, mcp, leverage-yield, bridge, architecture]
---

# Plan: money market tools for the SODAX MCP

Second pass, 2026-12-04: every claim below was read in code or run. What to code per step is in `plan-steps.md`.

Read: `gosodax/sodax-mcp` `feat/162-leverage-yield-tools` (`7e2f866`), sodax-backend `origin/development`
(`1b35ed91`), sodax-sdks `origin/main` (`d32acbb0`), the installed `@sodax/sdk` 2.3.0-rc.4, sodax-frontend
`origin/main`. Run: a read-only probe of the installed SDK against the live hub.
**[verified]** = read in code. **[run]** = run, 2026-12-04. **[derived]** = follows from those, not run.

## The design in six lines

1. A money market action is **not an intent**: no quote, deadline, solver or cancel. Nothing in `shared/intent/`
   applies. It is one transaction on the source chain that makes the user's hub wallet run a fixed call list.
2. **The SDK is used in parts, not as one call.** Its `build*Data` gives the call list (pure, no read). The server's
   own `adapter.message` and deposit builders make the transaction from it, as they do for a leverage withdraw and a
   swap. `createSupplyIntent` and friends are not called: they bundle reads, checks and the build, and the server
   already owns each of those.
3. **Simulate, then sign.** The hub run of that exact call list is simulated before any step is returned.
4. **The relay is the status.** No backend row exists, so `Followed.status` is the transaction's relay packet and
   `submit` is the relay's own submit. `shared/follow.ts` is used as it is.
5. **`executed` is not the end.** The hub receipt must carry the lending pool's own event for this user; a borrow or
   withdraw then waits for the last hop, with the bridge's check moved to `shared/`.
6. **Stages by data.** EVM spokes first. Sonic and each non-EVM family are rows in `sources.ts`, off until proven.

## Facts

**Backend**
- **[verified]** `apps/api/src/api/moneymarket/moneymarket.controller.ts`: six `GET` routes, no build, submit or
  status. Scopes in the whole repo: `swaps:read|write`, `bridge:read|write`. Position rows carry no health factor.
- **[run]** `GET /v1/be/moneymarket/borrowers` returns hub wallet addresses (`{ borrowers, total, offset, limit }`).

**SDK, installed 2.3.0-rc.4**
- **[verified]** `MoneyMarketService.buildSupplyData(srcChainKey, token, amount, toHubAddress)`,
  `buildRepayData` (same), `buildBorrowData(fromHubAddress, dstAddress, token, amount, dstChainKey)`,
  `buildWithdrawData` (same) are public and synchronous.
- **[run]** `spoke.simulateDeposit` of a 1 USDC supply from Arbitrum for an address that holds nothing:
  `{ ok: true, value: true }` in 280 ms. So a supply or repay is simulated without the tokens being there.
- **[run]** `spoke.simulateRecvMessage` of a borrow by a wallet with no collateral: `ok: false`, the message
  "Function should have reverted with Simulation completed". **The simulation says yes or no, never why.**
- **[verified]** `simulateDeposit` refuses the hub as a source ("Hub chain id is not supported").
- **[run]** `moneyMarket.data.getReservesHumanized()`: 42 reserves, 2.2 s. With `formatReservesUSD`: supply and
  borrow APY, LTV, liquidation threshold, available liquidity, caps, frozen, paused, price. Reserves are the vault
  tokens (`sodaUSDC`); a chain's token maps to its reserve by `token.vault` in `moneyMarketSupportedTokens`.
- **[run]** `uiPoolDataProviderService.getUserReservesHumanized(hubWallet)` + `formatUserSummary`: health factor,
  collateral, debt, available borrows, in 283 ms. `calculateHealthFactorFromBalancesBigUnits` is exported.
- **[verified]** Allowance spender for a supply or repay: an EVM spoke's `assetManager`; from Sonic the user's
  router (`hubProvider.getUserRouter`). Stellar checks a trustline instead.
- **[verified]** The partner fee is `this.partnerFee` (instance config), taken on a borrow. The server's instance
  sets none, so no fee is taken and a connection's fee can't be passed.
- **[verified]** No "max": a withdraw or repay carries a fixed amount.
- **[verified]** `RecoveryService` exists (`fetchHubAssetBalances`, `withdrawHubAsset`): "assets stranded in a
  user's hub wallet when a cross-chain flow fails mid-flight".
- **[verified]** `main` has `assertReleaseRecipientReady` and an MPC payout minimum that rc.4 lacks. The server has
  its own `recipientReady` / `checkRecipient`.

**Hub, live**
- **[run 2026-12-07]** 244 money market tokens on 22 chains in the packaged config, 39 vaults. 42 reserves on the
  pool: 2 frozen, 12 with borrowing off, 2 that are not collateral (LTV 0), all 42 with a supply cap, 30 with a
  borrow cap, 3 e-mode categories, no isolation or siloed reserve. 5 reserves have no token in the pinned config
  (sodasftUSD, sodahyTB, ZEC, XRP, ADA): readable, not actionable here.
- **[run 2026-12-07]** **A vault holds each chain's token separately, with a cap per chain**
  (`EvmVaultTokenService.getTokenInfos` → `isSupported`, `maxDeposit`; `getVaultReserves` → what it holds). The pool
  had 207,580 USDC to lend while Avalanche's share was 6,001 and Redbelly's 616: a payout is bounded by the
  destination chain's share, not by the pool. ETH from Stellar, Redbelly and Hedera had no room left: a supply or a
  repay from there is refused by the vault. bnUSD is at its cap on almost every chain.
- **[run 2026-12-07]** **Each EVM spoke has a rate limit, a token bucket per token, shared by every user.** Its
  address is `assetManager.rateLimit()` (registry: `onchain find ratelimit`); `getAvailable(token)` is what can
  leave now, `tokenConfigs(token)` is (rate per second, last update, available, max). Read on Arbitrum, Base,
  Avalanche and BSC: USDC max 30,000, refilled in 3 h; ETH 13.38 in 3 h; bnUSD 10,000 in about 5 days; SODA
  500,000. It binds before the vault's share for bnUSD, SODA, AVAX and BNB (Arbitrum bnUSD: 297,977 held, 10,000
  can leave). The SDK has the ABI for the getter only and reads the limit on NEAR alone. The hub simulation does
  not run the spoke, so it cannot see this.
- **[run 2026-12-07]** The hub vault has its own `rateLimits()` contract (`supplyLimit`, `lastUpdate`, the rest
  unnamed). It runs inside the hub transaction, so the simulation covers it, without a reason.
- **[run 2026-12-07]** History exists outside the API: the public explorer (`sodaxscan.com/api/messages`) types each
  message `Supply | Borrow | Withdraw | Repay` and filters by `dest_address` = the hub wallet without `0x`, with
  status, both transaction hashes and a text such as "Borrow 240.0126 bnUSD". The backend indexes the pool's
  events too (`MONEY_MARKET_EVENTS`) and serves no route over them; `/portfolio/history` is for tracked treasury
  addresses only.
- **[run 2026-12-07]** The explorer lists 10 money market messages still `pending` with no hub transaction, the
  oldest about a year old. That fits "a hub run that fails is never `executed`"; the cause of each is not known.
- **[verified]** Of the 5 reserves with no token in the pinned config: XRP, ZEC and ADA are in SDK 2.4.0 (npm
  `latest`), on MPC-relay chains, so out of scope whatever the pin; sodasftUSD is frozen and empty; sodahyTB is
  supply-only collateral with no token in any SDK version. 2.4.0 also lists Tron, TON and Monad; Monad is an EVM
  spoke and would come with a pin bump, which is its own change.
- **[run 2026-12-07]** The reserves read took 2.2 s on 2026-12-04 and 5.6 s on 2026-12-07: cached, never per call.
- **[run]** The lending pool emits Aave's own events: in the last 120k Sonic blocks, 6 `Supply`, 8 `Borrow`,
  30 `Withdraw`, 13 `Repay`, matched by their Aave signatures. `Supply`'s `onBehalfOf` is topic 2.
- **[verified]** `executed` on an EVM destination is written from a successful receipt (memory
  `intent-relay-executed-semantics`). **Not known:** whether a failed call list reverts the whole hub transaction or
  leaves the minted asset in the hub wallet; the contracts repo returns 404 for this account. Line 5 of the design
  makes the answer not matter for correctness.

**MCP server, this branch**
- **[verified]** `sodax_resolve_token` and `sodax_get_balance` are registered once for whichever keyed toolsets are
  on (`server.ts` `registrarsFor`), each call naming its catalog with `for` (`swap` or `bridge` today). Leverage
  takes the swap's catalog. The money market's tokens are another list, so it needs its own purpose and catalog.
- **[verified]** `bridgeLimit` (`sodax.ts`) already reads the same vault figures through the SDK's bridge
  (`DEPOSIT_LIMIT`, `WITHDRAWAL_LIMIT`), bounded and on the hub RPC.
- **[run 2026-12-07]** The builder tool `sodax_get_user_position` passes its address straight to
  `/moneymarket/position/:address`, which is keyed by hub wallet: a user's own address gets a 404. The toolset's
  `withBuilder` line sends agents to `sodax_mm_position`.
- **[verified]** `adapter.message(source, { kind, sender, hubWallet, payload })` builds a message with the SDK and
  requires it to be exactly that payload to that hub wallet from that sender, no value; on Sonic the wallet router's
  `route` (`shared/sources/evm.ts`). `MESSAGE_KINDS` is `["withdraw", "cancel"]`.
- **[verified]** `sodax.ts` already wraps `spoke.evm.deposit` raw (`rebuildSwapTx`), `spoke.deposit` raw
  (`buildNonEvmDeposit`), `spoke.sendMessage` raw (`buildMessage`), `hubBalances` (one multicall), `userHubWallet`,
  `getEvmReceipt`, `approveCalldata`. All skip the simulation, because a backend build ran it.
- **[verified]** `Followed` needs `status`, `submit`, `mark`, `toState`, `waitUntil`. `checkSent` on a spoke looks for
  the connection's `Message` log carrying the mark; on the hub it looks for an intent log unless the product is
  `bridge`, so a Sonic source needs a new branch there.
- **[verified]** `relay.ts` has `submitRelayTx` (with `data` for chains whose message carries a hash only) and
  `getRelayTransactionPackets`; packet statuses `pending | validating | executing | executed`.
- **[verified]** `viem` is a devDependency: runtime code can't decode with it. Tests can.
- **[verified]** Non-EVM `message` checks only the program the build calls (`leverage/families.ts`), which is why
  leverage keeps those families off.

**Web app (the production path)**
- **[verified]** `apps/web` runs supply and withdraw only (`save/`). A full withdraw is the aToken balance as read.
  Borrow and repay run only in the SDK's demo app.

## What changed from the first pass, and why

| First pass | Now | Why |
| --- | --- | --- |
| Call `create*Intent` raw | `build*Data` + the server's own builders | The pieces exist and are checked already; nothing new to trust. |
| A runtime payload decoder | A golden fixture per action, decoded in a test | No `viem` at runtime; the SDK is pinned exactly and is the reference everywhere else in this server. An SDK bump that changes a call list fails CI. |
| Trust `executed` | The pool's event in the hub receipt | The one thing not readable (a failed call list) stops mattering. |
| Simulation gives the reason | Reasons are worked out first, the simulation is the last yes or no | Run: it returns a boolean. |
| Sonic with the first sources | Sonic is its own stage | No hub simulation in the SDK; `checkSent` needs a branch; another spender. |
| Partner fee "out" | Nothing to do | The server's SDK instance has none. |

## Scope

In: reserves; a wallet's position with health factor; supply, withdraw, repay, borrow; track. From EVM spokes. A
borrow or withdraw pays out to the same chain, or another one (`toChain`, `toAddress`).

Later, by data: Sonic; Solana, Sui, Stellar, NEAR, Injective. Later, its own tool: `sodax_mm_history` over the
explorer's messages (a service outside the API, with no tests of its own: best effort, never used to decide).

Out: Bitcoin and MPC-relay chains; supplying or repaying for another wallet; e-mode, collateral toggle, repay with
aTokens; bnUSD's own borrow path until its fixture exists; a recover tool for a stranded hub asset (the track result
names the balance; the tool is a follow-up).

## Tools (toolset `moneyMarket`, `SODAX_MONEY_MARKET_TOOLS_ENABLED`, off by default)

| Tool | In | Out |
| --- | --- | --- |
| `sodax_mm_markets` | `chain?`, `token?`, `action?` (`supply` \| `borrow`) | Per reserve: supply APY, borrow APY, LTV, liquidation threshold, liquidity left, caps, state, whether it counts as collateral. Per chain its token is on: how much can still be supplied from it and how much can be paid out to it. `action` keeps the reserves open for it now. A reserve with no token here is listed as read-only. |
| `sodax_mm_position` | `address`, `chain` | Supplied and borrowed per token with USD, health factor, what can still be borrowed. |
| `sodax_mm_supply_prepare` | `chain, token, amount, address` | Approve steps if needed, the deposit, `actionId`. |
| `sodax_mm_repay_prepare` | same; `amount` or `"max"` | Same; health factor after. |
| `sodax_mm_withdraw_prepare` | `chain, address, token, amount \| "max", toChain?, toAddress?` | One message, health factor before and after, `actionId`. |
| `sodax_mm_borrow_prepare` | same, no `"max"` | Same. |
| `sodax_mm_submit_and_track` | `txHash, actionId` | The follow states. |

`chain` on the position is required: the same address has a separate position per chain it supplied from.

Shared, not new: `sodax_resolve_token` and `sodax_get_balance` take `for: moneyMarket` (the money market's token
list, from the packaged config). The agent has no other way to learn a token's address or whether the wallet holds
enough, and no tool of this toolset reads a balance for it.

## Guards, in the order prepare runs them

1. Chain, token, address resolved as the swap tools do; the source family is on for the action; the token is in the
   packaged `moneyMarketSupportedTokens` for its chain; a 64-hex "address" is refused.
2. Reserve state, with the reason in words: frozen or paused; borrowing disabled; cap reached; liquidity short.
   Then the vault's share of the chain: a supply or repay needs the chain's token supported and room under its cap;
   a borrow or withdraw needs the payout chain to hold the amount and its rate limit to let it out now
   (`getAvailable`), and a refusal names the chains that do. The bucket is shared: another user's payout can use
   it between prepare and the last hop, which then waits for the refill. Payout chains in this issue: EVM spokes,
   where both can be read.
3. The wallet: balance for a supply or repay (`walletBalance`); supplied amount for a withdraw; debt for a repay.
4. Health factor after a borrow or withdraw, from the summary (with the user's e-mode category, if they are in one): under 1 is refused with no amount
   named (a borrow is already held to the pool's `availableToBorrowUsd`); under the warn line the result carries
   `confirm` and the wallet send's warning.
5. The payout's recipient: `checkRecipient`.
6. The call list from `build*Data`, then the simulation of exactly that list. A no here, after 2 to 4 passed, is
   reported as "the hub refused it" with no guessed reason, and logged.
7. The steps, through the checks `shared/sources` already makes.

## States

| Relay packet | Hub receipt | Supply, repay | Borrow, withdraw |
| --- | --- | --- | --- |
| none, tx unseen | | `pending / not_mined` | same |
| none, tx seen | | submit, then `pending / submitted` | same |
| `pending`, `validating`, `executing` | | `in_progress / relaying` | same |
| `executed` | the pool's event for this hub wallet | `delivered / confirmed` | `delivered / final_hop`, then `confirmed` from the last hop |
| `executed` | no such event | `needs_support / hub_refused` + the hub asset balance | `needs_support / hub_refused` |
| waiting past the limit | | `needs_support / stalled` | same |

`hub_refused` is one new `NeedsSupport` reason. There is no `failed` with funds returning: nothing returns by itself.

## Settled

- Money market, not a market maker: the user approved this plan and had the issue opened (2026-12-07).
- Key scopes (user, 2026-12-07): `SWAP_SCOPES`, as leverage. No service checks a money market scope today, so the
  key only says who the caller is.
- Warn line for the health factor (user, 2026-12-07): 1.5.
- No backend lane (user, 2026-12-04): the MCP builds, submits to the relay and follows it.
- Non-EVM families in this issue (user, 2026-12-07): Solana, Sui, Stellar, NEAR and Injective as a source and as a
  payout chain, not a later stage. Sonic stays its own stage. A family × action that cannot be shown safe stays off
  in `sources.ts`. What differs from EVM: no rate-limit read on a non-EVM payout chain (said in the result, as the
  bridge tools leave it unchecked); the sent transaction is tied to its record by the relay packet (`dst_address`,
  `payload`), since `checkSent` reads no non-EVM chain.
- Low health factor (2026-12-07, user approved the cut the same day): under 1.5 a borrow or withdraw is ready to sign
  and carries `confirm` plus the `low_health_factor` warning in the wallet send, which the user confirms anyway. The
  earlier `status: "confirm"` round trip with `acceptLowHealthFactor` was cut as a repeat of that confirmation.
- Simplicity cuts (user, 2026-12-07): a refused payout no longer names other chains that could pay (it pointed at
  `sodax_mm_markets` instead, which lists each chain's payout room), and a health factor refusal names no "largest
  safe" amount. About 170 runtime lines out.
- A short allowance that is not zero is reset to zero before the approve, for any token (USDT-style tokens revert
  otherwise, and nothing says which tokens do).

## Not proven until a canary run

- What the relay shows for a hub run whose calls fail (never `executed`, or `executed` without the event). Both are
  handled; which one tells how long a user waits before `needs_support`.
- That a spoke deposit's `Message` log carries the supply payload as a bridge's does. **[derived]** from the bridge
  using the same asset manager call; one real supply shows it.
- What a payout over the spoke's rate limit does: whether the relay retries the last hop after the refill or
  leaves it. The guard keeps this server from causing it; the bridge tools do not read the limit.
- `"max"` on a repay leaves dust debt (interest between prepare and the hub run). Mine: accept it and say so; never
  send more than the debt read, so nothing is stranded in the hub wallet.
- The relay's rate limit on `submit` from one server address.
