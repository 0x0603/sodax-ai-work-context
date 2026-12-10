---
type: plan
repo: builders-sodax-mcp-server
github: 159
updated: 2026-12-08
related_issues: [147]
---

# Evidence for the #159 plan

What `plan.md` rests on. Tags: **[V]** read in code, **[L]** read live, **[D]** derived, **[J]** judgement.
Sections 2 and 4 hold private backend detail: never cite them in the public repo, issue or PR.

Commits read: sodax-mcp `feat/147-bridge-tools` @ `0065ddc` (then `4776c64`, see 1); sodax-backend
`origin/development` @ `4233389b`; sodax-sdks `origin/main` @ `81835eeb` (the MCP pins `2.3.0-rc.4`: re-check
SDK-derived points on the pinned build when coding).

## 1. MCP today [V]

- Sizes: `swap/track.ts` 542, `bridge/track.ts` 529, `swap/sourceTx.ts` 201, `swap/cancel.ts` 377,
  `swapDecisions.ts` 1,044, `bridgeDecisions.ts` 323; stores: `quoteCache` 333, `quoteStore` 157,
  `memoryQuoteStore` 191, `redisQuoteStore` 412, bridge 76 + 141 + 240 + 179 (at `0065ddc`).
- States: swap track 17, bridge track 8 + 11 `not_submitted` reasons (12 with `other_bridge` since `4776c64`),
  cancel 10. Alert kinds: 22, of which 2 are tool errors.
- Pre-sign rebuild, kept (user, 2026-12-01: light and stateless): `bridge/build.ts` ~200 lines plus swap's compare,
  only `SWAP_MISMATCH` / `BRIDGE_MISMATCH`. It protects MCP users only: the web app signs Swaps API builds unchecked
  (sodax-frontend `main` @ `95ecf274`, `apps/web/app/(apps)/swap/_components/swap-confirm-dialog.tsx:252-260`). A
  team topic, not this issue.
- Stored flags: `depositTxHash`, `handedOver` (5 values + `outranked` ordering), `submitRefused`, `submitRetryAt`,
  `trackedSince`, relay claim tokens (`swap/quoteStore.ts`); bridge `depositTxHash`, `handedOver` (4), `submittedAt`,
  and since `4776c64` `holderOf(txHash)`.
- Only track uses: `sodax.ts` `getHubTx`, `relayPackets`, `hubIntentClosed`, `bridgeHubAsset`; `swapsApi.ts`
  `getHubIntent`. `relaySpokeTx` is used by track's refund and by cancel.
- `nextAction`: 7 types with nesting; only `tools/__fixtures__/nextActionRuntime.ts` runs the counters. Text
  content is `JSON.stringify(out)` (`tools/actionTool.ts:137`).
- A toolset is wired in 8 places: `profiles.ts` (`PROFILES`, `Toolsets`, `describeProfiles`, two flag parsers,
  `TOOLSET_SCOPES`), `server.ts` (`INSTRUCTIONS`, `STATIC_REGISTRARS`, `seedToolRegistry`), `toolRegistry.ts`
  (`ToolModule`, two count records, `toolGroup`, `getStaticToolCounts`), and two booleans threaded through about 20
  lines of `index.ts` and `connection.ts`.
- Typechecking tests: `tsc` with the `exclude` dropped gives **143 errors in 28 test files**; about 45 are in
  files the issue deletes (`swapTrack`, `swapNonEvm`, `sources`, `sourceTx`, `bridgeTrack`, `swapCancel`).
- `swapsApi.ts` `toActionError` has no 409 branch: a "submitted with another payload" answer is
  `UPSTREAM_UNAVAILABLE`, retryable. `bridgeApi.ts` maps 409 to `submitted_differently`.
- Partner fee: set on the connection (query, headers, env), never a tool input (`services/partnerFee.ts`). Only
  the builder instructions remind the agent to ask about one (`server.ts:46`); swap and bridge instructions don't.
- `connectionFor(hub)` is `undefined` and `hubConfig.addresses` has no connection address (pinned `@sodax/types`).
- Pinned `@sodax/types` `2.3.0-rc.4` chain families: EVM, SOLANA, INJECTIVE, BITCOIN, STELLAR, SUI, ICON, NEAR,
  STACKS. No `isMpcRelayChainKey`, no MPC code in the MCP.
- `4776c64` ("keep one deposit tx to one build"): adds a tx -> build index to both bridge stores, the
  `other_bridge` reason, and a swap `deposit_mismatch` that is followed when the backend already has it.

## 2. Backend [V], private

- **swaps `submitTx`** (`swaps.service.ts`): idempotent per `(txHash, srcChainKey)`; same payload `duplicate`,
  another payload 409 (`acceptDuplicate`); a new intent past its deadline 400; a hub tx whose indexed events show it
  created only other intents 400 (`assertHubTxCreatedOwnIntent`, no RPC). The DTO checks the hash's shape only.
  Nothing ties a spoke tx to the intent at submit: a wrong hash becomes a row the drainer retires by age, with a
  page.
- **swaps status** (`submit-tx-db.service.ts` `getSubmitTxStatus`): `pending -> relaying -> relayed ->
  posting_execution -> posted_execution -> solved | failed`. A retrying failure is reported as its in-flight step;
  an abandoned non-success row is wire `failed`.
- **`intentCancelled`** is set in three branches only, checked in this order: `relayedForRefundAt` (no flag),
  `SOLVER_NOT_INGESTED_REASON`, `SOLVER_FAILED_REASON`, `abandonedAt` (no flag, "flagged for manual review"),
  terminal failure (journal read, 5 s freshness cache). The alerter abandons a cancelled row as well
  (`lastLookThenAbandon`: "`cancelled` (the user already has their funds back)"); interval 5 min, grace 5 min. So
  for a row failed for another reason, the flag shows only until it is abandoned.
- **Cancel detection** in the drainer: `postToSolver` and `resolveSolverStatus` permanent-fail a row whose journal
  says cancelled ("Intent cancelled on-chain", "Solver reported FAILED; intent cancelled on-chain"). No route
  follows a cancel: `/intents/cancel` builds, `/intents/submit` relays (scope `swaps:write`).
- **Expiry** (`handleExpiredTerminal`): a row with no hub intent, from a spoke, is relayed for refund
  ("relaying past the deadline creates the hub intent so the intent-canceller cancels it and refunds"); a hub
  intent is the canceller's. `relayForRefund`'s comment names the gap for an unrelayed deposit ("funds stranded
  with no hub intent for the canceller to cancel"). A first submit after the deadline never becomes a row (400).
- **bridge `submitTx`** (`bridge.service.ts`): idempotent, 409 on another payload. No deadline ("Bridge has NO
  solver/journal terminal authority and NO intent deadline", `submit-bridge-txs/constants.ts`), no sender check.
- **bridge status**: `pending | relaying | relayed | executed | failed` + `abandonedAt`. `executed` with no second
  leg (`planLegs` -> `destination: 'none'`, every non-MPC spoke) records the hub tx as `dstIntentTxHash`
  (`types/submit-bridge-tx.ts`). Give-up: `BRIDGE_TX_MAX_RELAY_AGE_MS` 30 min, alerter every 5 min.
- `HookFailed`: 0 hits in bridge-api and swaps-api.
- `dstChainKey` on bridge submit is optional, required for an MPC source, and turns on the MPC release leg.
- **`POST /swaps/intents/packet`** (`swaps:read`): body `chainId` (string), `fillTxHash`, `timeout` (integer >= 1,
  default ~60 s); calls the SDK's `getSolvedIntentPacket`; `RELAY_TIMEOUT` -> 504. The DTO describes `chainId` as
  the destination chain: wrong, see 4.

## 3. SDK and demo [V]

- `runBackendSubmitTx` / `pollBackendSubmitTx` (`packages/sdk/src/backendApi/`): POST submit-tx, poll status to
  the terminal status; `failed` or `abandonedAt` ends it. No source check first ("the backend verifies itself").
- `SwapService.completeSwap` / `BridgeService.completeBridge`: on any backend non-success fall back to the client
  relay ("re-relay / re-post are idempotent", "relay and solver dedup").
- `BridgeService.submitTx`: success is `executed` + `result.dstIntentTxHash`, returned as `dstChainTxHash`; the
  demo's Bridge API card prints it as the destination tx. The SDK stops at the hub too.
- `backendRelaysBridge(src, dst)` keeps the SDK off the backend for an MPC end; `getDetailedStatus` treats an
  abandoned record as stale and asks the relay.
- `cancelIntent`: sends the cancel, then `relayTxAndWaitPacket`; on the hub it is done once mined.
- Demo Swaps API card and `apps/swap-api-example`: `createIntent` -> sign -> `submitTx` -> poll
  `getSubmitTxStatus` until `solved | failed`. The same flow the issue asks for.

## 4. Traced assumptions

1. **Swap arrival [L].** Public relay, `get_transaction_packets`, fill `0xf113095c…94ce61` (from the SDK's
   `getSolvedIntentPacket.e2e.test.ts`): 2 executed packets under `chain_id` 146 (hub), both to 26745; `success:
   false`, 0 packets under 26745. The fill tx is on the hub, so `/swaps/intents/packet` wants the hub chain key.
   - Finding, sodax-sdks: `waitForIntentDelivery({chainId: dst})` passes the destination key into
     `getSolvedIntentPacket`, which asks the relay under the destination's id; the docs example and the backend DTO
     text say the same. By the read above that finds nothing. Not checked: whether any caller hits it (the e2e test
     itself passes the hub key).
2. **Cancel flag [V].** See 2, `intentCancelled`. Finding, sodax-backend: a confirmed cancel on an abandoned row
   reads "flagged for manual review" with no `intentCancelled`, because the `abandonedAt` branch precedes the
   journal check.
3. **Hub `Message` [L].** Sonic receipt of the same fill: status 1, two logs with the `Message` topic, both from
   `0x4555ac13…3c88ed`; the pinned SDK config doesn't name that contract (see 1).
4. **MPC [V].** None in the pinned SDK (see 1).
5. **Wrong id, right hash [D].** Identical builds give one payload (`duplicate`). Different builds: the first
   payload stands; a swap's stored intent is reconciled with the hub's after the relay; an EVM bridge is relayed by
   hash alone (SDK `resumeAtomicBatch`: "relayed by its hash alone, so the lost `relayData` is not needed"); a
   Solana bridge with the wrong payload is refused by the relay, abandoned, and the right id then gets 409.

Not traced: the journal indexer's lag (no code states it; bounded by the 10 min cancel window); `/intents/submit`
for a Solana deposit past its deadline (the same call the current `refundExpired` makes, not run here).

## 5. C1: questions for the backend owners (2026-12-04)

Sent to confirm or correct what #161 relies on (R0bi7's C1); from 2 and 4.

1. Swap and bridge submit-tx don't tie a transaction to its intent or `relayData`: the DTO checks the hash's shape
   only, and a wrong hash becomes a row the drainer retires by age. Bridge submit-tx has no deadline and no sender
   check. (The MCP checks EVM transactions itself; non-EVM ones go as they are.)
2. 409 = the same `(txHash, srcChainKey)` already submitted with another payload; the same payload is `duplicate`.
3. Past the deadline the MCP relays a refused spoke deposit once through `/intents/submit`: is a second relay of the
   same deposit harmless if the backend also relays it for refund?
4. `POST /swaps/intents/packet` takes the hub chain key as `chainId` (a fill is a hub tx), not the destination.
5. A bridge tx with more than one message: which packet does the bridge service follow?

### Answers, from backend code (`development` 9f3d95a3) and the live API (2026-12-08)

1. **Confirmed.** Swap submit-tx: shape-only DTO, first payload per `(txHash, srcChainKey)` stands, a new swap past
   its deadline 400, hub tx checked against indexed events. Nothing ties a spoke tx to the intent at submit; after the
   relay `settleStoredIntent` (`submit-swap-txs.task.ts`) REPLACES the stored intent with the one the hub journal shows
   the tx created ("[SWAP INTENT CORRECTED]"). So a wrong hash makes the service follow another swap: the MCP's own EVM
   check is what ties it; non-EVM stays the known limit. Bridge submit-tx: idempotent, 409, no deadline, no sender.
2. **Confirmed.** `acceptDuplicate` (`swaps.service.ts`): another payload 409 "the first submission stands".
3. **Moot and harmless.** The service relays for refund only rows it holds (`relayForRefund`, and it re-relays itself,
   `lastRefundRelayAt`); a deposit refused past its deadline never becomes a row (400). On the hub, `ConnectionV3.sol`
   `require(!receipts[srcChainId][_connSn], "Message already processed")`; the relayer treats "Duplicate Message" as done
   (`intent-relay/relayer/executor.go`).
4. **CHANGED, a bug in #161/#163.** sodax-backend #1688 (2026-12-04, in `development`, not in `main`): `chainId` is the
   destination; the hub key is refused 400 ("sonic is the hub…"); one fill paying a chain twice is 422
   (`solved-intent-packet.ts` `waitForPayoutPacket`). Live, fill `0xf113095c…94ce61` to `hyper`: production `sonic` 200
   (0.46 s), `hyper` hangs ≥25 s; canary `sonic` 400 (0.8 s), `hyper` 200 with the right `dstTxHash`. Fixed in #161
   `3146c35` and #163 `282e986` (2026-12-08): ask under the hub key, on SWAP_REJECTED under the destination's; a refusal of
   both ends the arrival wait (`final_hop`, no retry).
5. **Answered.** `relay-poll.ts` `pollRelayPacket`: the first packet whose `src_tx_hash` and source chain match ("one
   deposit tx carries one relay message"); not executed → not found, even if another is. Every MCP tx carries one message.

Re-read 2026-12-09 on `development` bce746b3 (13 commits later: API keys on GETs, fast-lane, cancel-verdict proof,
relay-submit error classes): 1-5 unchanged. A packet not executed yet: `waitForPayoutPacket` long-polls up to
`timeout` (max 25 s, `INTENT_PACKET_MAX_TIMEOUT_MS`), then `GatewayTimeoutException` 504 (`swaps.service.ts`
`getSolvedIntentPacket`). The MCP maps 504 to `UPSTREAM_UNAVAILABLE`, so `arrival` retries. Also there: `POST
/swaps/intents/extra-data` recovers Solana/Bitcoin relay data from a tx hash (relevant to the C2 cutover).
