---
type: plan
repo: builders-sodax-mcp-server
github: 159
updated: 2026-12-01
related_issues: [147, 160, 127, 132, 129, 125, 137, 138]
---

# Plan: follow sent swaps and bridges from the backend's status

The design to build. Evidence for every claim (file, commit, live read) is in `plan-evidence.md`, section by number.
Worktree `builders-sodax-mcp-server-wt-159`, branch `feat/159-track-from-backend-status`, at the bridge branch's
`4776c64`, no commits. Plan only: code starts on the user's explicit go.

## Why every feature breeds review findings

Not the amount of code: the shape. Track answers from four sources that can disagree (own store, source chain,
relay/hub, backend row), and each disagreement became a status, a stored flag and an alert.

- Stored flags need clearing (`depositTxHash`, `handedOver`, `submitRefused`, `submitRetryAt`, relay claims, and
  since `4776c64` a tx -> build index). Every entry point has to handle each one.
- Statuses are a product, not a list: status x chain family x build/no build x alerted.
- Tests aren't typechecked, so a move breaks them silently.

Three rules the design follows:

1. **One source per question.** Is it mine: the record. Where is it: the backend row. Nothing else.
2. **State is a pure function** `(record, row, now) -> state`, one exhaustive `switch` per product ending in
   `never`. The record holds only write-once facts (`trackedSince`, `cancelTxHash`): nothing to clear.
3. **Decision is a pure function** `state -> nextAction`, one table for swap and bridge; wording differs by a noun.
   A new status fails to compile until the table has its row.

## Changes to the issue text (user to approve, then edit #159's body)

1. `delivered` carries `arrival: "confirmed" | "final_hop"`: a bridge's `executed` to a spoke is the hub tx, not
   arrival, and the backend doesn't read `HookFailed`. A swap's arrival is confirmed through the API (Design).
2. The EVM check is per source kind, not "a connection message" for all (Design).
3. Commit 1 excludes by name the test files commit 4 deletes: 143 type errors today, ~45 of them there.
4. One generic record store for swap and bridge, instead of two simplified ones.
5. A global cap stays (a full store refuses prepares, never evicts); the per-key cap goes, said in the README.
6. `ask_user` and `wallet_send` need fields the issue doesn't name (Agent contract).
7. The contract covers all ten tools, the token and balance tools included.
8. Alerts: 22 kinds -> 3 (`swap_error`, `bridge_error`, `submit_refused`).
9. Keep one stateless refund relay (user, 2026-12-01), against "remove its refund relay".
10. Add the swap arrival check (user, 2026-12-01).

## Design

### States (shared by swap and bridge)

| State | Swap row | Bridge row | nextAction |
| ----- | -------- | ---------- | ---------- |
| `not_found` | no record for the id | same | `ask_user` (the id) or `done` |
| `pending` | `pending`, or submitted and no row yet; EVM tx not mined | same | `call_tool`, `afterSec` |
| `in_progress` | `relaying`..`posted_execution`, an unknown status; cancel sent < 10 min | `relaying`, `relayed` | `call_tool` |
| `delivered` | `solved` | `executed` | `done`, or `call_tool` while `final_hop` is still checkable |
| `failed` | `failed` + `intentCancelled` or `relayedForRefundAt`, or relayed for refund here; or cancellable | - | `done`; cancellable -> `ask_user` cancel |
| `needs_support` | other `failed`, `abandonedAt`, 400/409 at submit, past its bound | `failed`, `abandonedAt`, 409, past bound | `done`, never "send again" |

Refusals before submit, with `ask_user` for the right hash, not states: a hash of the wrong shape; an EVM receipt
that reverted or lacks the expected log.

Bounds, from `record.trackedSince` (written once): swap = deadline + 30 min, bridge = 45 min (the backend gives up
at 30 + 5), cancel = 10 min. Past a bound `pending` / `in_progress` become `needs_support`, worded "still in
progress, track later with this hash". An EVM tx no node has after 2 min -> `ask_user` for the hash.

### Follow, one function for both tools

```
follow(product, {id, txHash}):
  record = store.get(id)                 -> not_found; another key's -> QUOTE_KEY_MISMATCH
  txHash = spell(record.srcChain, txHash)
  row = api.status(txHash)               // the record proves ownership, so the row is read first
  if !row:
    if evm: checkSent(receipt)           -> pending | ask for the right hash
    api.submit(record.submitBody, txHash)
        401/403/429/5xx -> retryable error
        refused, swap, spoke source, now >= record deadline -> relay once, state failed (refunding)
        refused otherwise (400/409)      -> needs_support (+ submit_refused alert)
    store.markTracked(id, txHash)        // write-once
  return toState(product, record, row, now)
```

- **No claim.** The backend's idempotency per tx is the claim. A call without the id is refused: the "follow a row
  without its build" path goes.
- **EVM check (`sentTx.ts`), presence only, nothing decoded.** Spoke: receipt succeeded and >= 1 `Message` log
  from the pinned `connection`. Hub swap: succeeded and >= 1 `IntentCreated` from the pinned intents contract. Hub
  bridge: succeeded and >= 1 log with the `Message` topic from any emitter (the pinned SDK config has no hub
  connection address; nothing is hardcoded).
- **Refund relay.** Always submit-tx first (the two clocks may differ). Only on its refusal, with the record's
  deadline passed and a spoke source: `POST /intents/submit` once (with the relay data where the chain commits only
  its hash). Idempotent, no flag. A relay that fails -> `needs_support`; the next call tries again. Hub source: no
  relay, "refunded automatically".
- **Swap arrival.** On `solved`: hub destination -> `confirmed`. Else, with a `fillTxHash`, call
  `POST /swaps/intents/packet` with `chainId` = the **hub** chain key and `timeout` ~8 s. Accept only
  `status === "executed"`, a `dstTxHash`, and `dstChainId` = the destination's relay id -> `confirmed`. A 504 or any
  failure -> `final_hop` and `call_tool` again until the swap's bound; never an error. No `fillTxHash` ->
  `final_hop`. A bridge to a spoke is always `final_hop`: "on its way; if not there in 15 minutes, support".
- **Kept:** `readWhileWaiting` (the 20 s in-call wait) and the `inFlight` dedupe.
- **Swap 409** gets its own mapping (today it falls to `UPSTREAM_UNAVAILABLE`, retryable).

### Cancel

1. Call 1 (`txHash`, `quoteId`): read the row. Cancellable = `whyNotCancellable(row) === undefined` (kept, pure)
   and no `record.cancelTxHash`. Build with `cancelStep(source, record.intent)` (the SDK check before signing,
   unchanged) -> `wallet_send`.
2. Call 2 (`cancelTxHash`): spoke -> `POST /intents/submit` once; hub -> nothing to relay. Write
   `record.cancelTxHash` (write-once). Then report the row:
   - `intentCancelled` -> `failed` (cancelled, refunded).
   - else within 10 min of the write -> `in_progress`.
   - else -> `done`: "the cancel was sent; sodax_get_balance on the source address shows the refund; if it isn't
     there, support". A second cancel is never offered.
3. Without the quote: refused, to support.
4. Gone: `getHubIntent` + `differingFields`, `depositsIntent`, `hubCancelled`, `sentCancel`, `unsubmittedDeposit`,
   `hubCancel`, and the statuses `not_a_cancel_tx`, `cancel_failed`, `deposit_unsubmitted`, `expired_unsubmitted`,
   `cancel_confirmed`, `cancel_relayed`.

### Record store

`RecordStore<T extends {id, keyHash, expiresAt}>`: `put`, `get`, `markTracked`, `markCancelSent` (both write-once).
Memory: a `Map` with one global cap. Redis: `SET NX PX` + `GET` + write-once field sets, no Lua. Used twice with a
prefix. TTL: swap = deadline + 30 min, bridge = 35 min. Full -> `RATE_LIMITED`, never eviction.

### Agent contract

Four flat types, full `args`, no nesting, no counters:

- `call_tool {tool, args, afterSec}`
- `ask_user {question, options?: [{label, call: {tool, args}}], answer?: {field, call: {tool, args}}}`: the agent
  fills one named field; the only merge left.
- `wallet_send {chain, steps, batch?, confirm: summary, expiresAt?, afterSend: {tool, args, needs}}`
- `done {outcome, tellUser}`

Text content starts with the instruction ("Next: call `sodax_swap_submit_and_track` in 15 s with ..."), then the
JSON; `structuredContent` keeps the full result. Applies to all ten tools. Dropped: `retryKey`, `maxAttempts`,
`consecutive`, `onExhausted`, `onDecline`, `sameArgs`, `until`, and `__fixtures__/nextActionRuntime.ts`.

### Layout

```
src/services/shared/   errors, resolver, tokens, units, usd, secrets, alerts, balance, partnerFee,
                       sources/ (build half), chain.ts (chainRead, spell), sentTx.ts (EVM check),
                       recordStore.ts (+ memory, redis), follow.ts, states.ts
src/services/swap/     quote, swapsApi, cancel, status.ts (row -> state), destination
src/services/bridge/   prepare, build, pair, catalog, bridgeApi, status.ts
src/tools/             nextAction.ts (4 types + schema), decisions.ts (state -> action), swap.ts, bridge.ts,
                       tokens.ts, toolsets.ts (the table)
```

- Renames: `SwapSource -> Source`, `SwapStep -> Step`, `SwapBatch -> Batch`, `SwapCatalog -> TokenCatalog`,
  `SwapToolName -> ActionToolName`, `resolveSwapChain -> resolveSourceChain`. A test enforces that nothing under
  `services/bridge/` imports `../swap/`.
- Toolset table: `{name, keyed, scopes, envFlag, defaultOn, registrars, instructions}`. `profiles.ts`, `server.ts`,
  `toolRegistry.ts`, `/health` and `index.ts` derive from it; `index.ts` passes one `enabled` record instead of two
  booleans. Instruction text is moved, not changed (the partner-fee reminder for builders included).
- One test fails when an SDK bump brings a chain family the catalog doesn't know, so MPC chains arrive as a
  decision (they are out of scope: user, 2026-12-01).

### Removed

`swap/track.ts`, `bridge/track.ts`, most of `swap/cancel.ts` and `swap/sourceTx.ts`, the read half of
`swap/sources/*` (`read`, `seen`, `prunes`, `checkSender`, `unreadable`), `source.ts`'s read helpers, eight store
files, `sodax.ts` `getHubTx` / `relayPackets` / `hubIntentClosed` / `bridgeHubAsset`, `swapsApi.ts` `getHubIntent`,
19 alert kinds, their tests and README sections. `relaySpokeTx` stays (refund relay, cancel). The adapters' build
half stays (`prepareSwap`, `cancelStep`, `depositStep`, `probe`, `txHash.spell`).

## Commits

1. `chore`: typecheck tests and fixtures (`tsconfig.test.json` in `pnpm checkTs`; doomed files excluded by name).
2. `refactor`: move shared code to `services/shared/`, renames, import-boundary test. No behaviour change: existing
   tests pass with import edits only.
3. `refactor`: toolset table. `/health`, `/api` and the landing counts byte-identical before and after.
4. `feat!`: record store, `follow`, states, cancel, refund relay, swap arrival; delete the track layer, its tests,
   alerts and README sections; drop the exclude list from commit 1.
5. `feat!`: four-type `nextAction`, text-first content, decisions table; delete the reference runtime; eval script
   (`scripts/eval/`, a real model with a fake wallet: happy path, wrong hash, expired quote, cancel) with its
   results in the PR.

Gates each commit: `pnpm lint`, `pnpm checkTs`, `pnpm test`. The pre-sign tests (`swapQuote`, `swapSafety`,
`swapHub` prepare half, `bridge/build*`, `sources` build half) change only in import paths. If #150 has merged,
merge `development` in before commit 1 (never rebase).

## Accepted risks

- A wrong or late status sends the user to support, never to send again.
- A wrong non-EVM hash is caught only by the backend (an abandoned row, a page).
- A wrong id with the right hash: identical builds are harmless (`duplicate`); different builds from Solana end at
  support after a 409. Say so in the PR.
- A bridge whose hub calls failed reads `executed`: `final_hop` wording is the only guard.
- A cancelled swap re-tracked after ~10 min reads "cancel sent, check the balance", not "cancelled".
- One key can fill the store until its records expire.
- No Redis: a restart loses the store; such a swap or bridge can't be tracked here afterwards.

## Open

- User: approve the ten changes above; then #159's body is edited to match.
- R0bi7's agreement: this reverses ADR 0001 D5's track checks; D3's rebuild stays.
- Backend owners only confirm `plan-evidence.md` section 2 (the AC "agree which checks submit-tx makes").
- #127 and #132 add server-side tracking: close or rescope once this lands.
- Two findings in other repos, context repo only until the user says otherwise (`plan-evidence.md` section 4).
- No estimate until the issue changes are settled.
