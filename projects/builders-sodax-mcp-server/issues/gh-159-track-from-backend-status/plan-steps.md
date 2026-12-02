---
type: plan
repo: builders-sodax-mcp-server
github: 159
updated: 2026-12-01
related_issues: [147]
---

# #159 implementation steps, commit by commit

For the agent that writes the code. `plan.md` is the design (what and why); this is where and in what order. Paths
are relative to the worktree `sodax-command-center/repos/client/builders-sodax-mcp-server-wt-159` (branch
`feat/159-track-from-backend-status`, at `4776c64`). Line counts and file lists were read at `4776c64`: re-run the
command given before trusting a list, the branch may have moved.

## Rules for the whole branch

- Commit or push only when the user asks in that message. One branch, five commits, merge `development` in (never
  rebase) if #150 has merged. No issue or PR numbers in commit messages; no attribution trailers.
- Public repo: nothing from `plan-evidence.md` sections 2 and 4 goes into code, comments, README or PR text.
- No `docs/kb/` in this repo (checked): say so in the PR, add none.
- After each commit: `pnpm lint && pnpm checkTs && pnpm test`. Install first (`pnpm i`); the worktree has no
  `node_modules`.
- A new state or record field needs: what sets it, and proof nothing has to clear it (workspace review rule).
- Wording rule for every sentence after a send: never "send again", never "arrived" without `arrival: confirmed`.

## Commit 1: `chore: typecheck tests and fixtures`

1. Add `tsconfig.test.json`: extends `tsconfig.json`, `noEmit`, `include: ["src/**/*"]`, `exclude` = `node_modules`,
   `dist`, plus the doomed files by name: `src/tools/swapTrack.test.ts`, `swapTrack.contract.test.ts`,
   `bridgeTrack.test.ts`, `swapCancel.test.ts`, `nextActionRuntime.test.ts`, `bridgeNextActionRuntime.test.ts`,
   `src/services/swap/quoteCache.test.ts`, `sourceTx.test.ts`, `src/services/bridge/store.test.ts`,
   `src/tools/__fixtures__/nextActionRuntime.ts`, `nextActionHarness.ts`, `nextActionChecks.ts`.
2. `package.json` `checkTs`: add `tsc -p tsconfig.test.json`. `tsconfig.contract.json` then duplicates it for the
   surviving contract tests: remove it from `checkTs` only if every contract test is covered.
3. Fix the remaining errors (143 total across 28 files before the exclude; list them with
   `pnpm exec tsc -p tsconfig.test.json | grep -o '^src[^(]*' | sort | uniq -c`). Fix types, not behaviour: build
   typed fakes, delete casts that compile away, `as never` only for deliberately invalid input.
4. Files that survive but hold track cases (`swapNonEvm.test.ts`, `swapHub.test.ts`, `sources/sources.test.ts`,
   `swapDecisions.test.ts`, `bridgeDecisions.test.ts`): fix them whole now; commit 4 deletes their track halves.

Done when: `pnpm checkTs` runs the new project green, and no test's assertions changed.

## Commit 2: `refactor: move the code swap and bridge share`

Moves and renames only. Use `git mv` so history follows.

| From `src/services/swap/` | To `src/services/shared/` |
| --- | --- |
| `errors.ts`, `resolver.ts`, `tokens.ts`, `units.ts`, `usd.ts`, `secrets.ts`, `alerts.ts`, `balance.ts` | same names |
| `sources/` (all files) | `sources/` |
| `source.ts` | `chain.ts` (keep every export for now; commit 4 trims it) |
| `sourceTx.ts` | `sourceTx.ts` (commit 4 shrinks it into `sentTx.ts`) |
| `destination.ts` | `destination.ts` (bridge `prepare.ts` uses `checkRecipient`) |

- Also `src/services/partnerFee.ts`, `trackWait.ts`, `ttlCache.ts` stay where they are (already neutral).
- Bridge still imports `../swap/quote.js` (`addressAsk`, 2 places) and `../swap/swapsApi.js` (types `EvmTx`,
  `asEvmTx`, `withoutIds`): move those four symbols to `shared/` (`shared/evmTx.ts`, `shared/addressAsk.ts`) rather
  than the files.
- Renames: `SwapSource -> Source`, `SwapStep -> Step`, `SwapBatch -> Batch`, `SwapCatalog -> TokenCatalog`,
  `SwapToolName -> ActionToolName` (+ `SWAP_TOOL_NAMES -> ACTION_TOOL_NAMES`), `resolveSwapChain ->
  resolveSourceChain`, `getSwapCatalog` stays (it is the swap catalog).
- New test `src/services/importBoundary.test.ts`: no file under `src/services/bridge/` imports `../swap/`, and
  nothing under `src/services/shared/` imports `../swap/` or `../bridge/`. `shared/sources/types.ts` imports
  `CachedQuote` from the quote store today: replace that with the minimal structural type it uses.

Done when: `grep -rn '"\.\./swap/' src/services/bridge` is empty; the diff has no logic change; tests pass with
import edits only.

## Commit 3: `refactor: one toolset table`

1. `src/tools/toolsets.ts`: `TOOLSETS = [{name: "builder" | "swap" | "bridge", keyed, scopes, envFlag, defaultOn,
   registrars, instructions}]`, moved from `profiles.ts` (`PROFILES`, `Toolsets`, `KEYED_TOOLSETS`,
   `TOOLSET_SCOPES`, both flag parsers) and `server.ts` (`INSTRUCTIONS`, `STATIC_REGISTRARS`). Text unchanged.
2. `profiles.ts`, `server.ts` (`seedToolRegistry`, `registrarsFor`, `enabled`), `toolRegistry.ts` (`toolGroup`,
   count records, `getStaticToolCounts`) derive from the table. `ToolModule` stays a union: the builder toolset has
   six modules.
3. `index.ts`, `connection.ts`: replace `swapToolsEnabled` / `bridgeToolsEnabled` (about 20 lines) with one
   `enabled: Record<KeyedToolset, boolean>` read once from env through the table.
4. Before the change, save `GET /health`, `GET /api` and the landing page for the four flag combinations; after it,
   diff them. They must be byte-identical. `describeProfiles` keeps its exact sentences (its tests don't move).

Done when: adding a toolset means one table entry plus its module (state that in the PR with the diff of a dry
run, not committed).

## Commit 4: `feat!: follow sent swaps and bridges from the backend's status`

Order inside the commit, so it compiles at each step:

1. **Store.** `shared/recordStore.ts` (`RecordStore<T>`: `put`, `get`, `markTracked(id, txHash, now)`,
   `markCancelSent(id, cancelTxHash, now)`, `count`, `close`, `clear`), `memoryRecordStore.ts` (a `Map`, sweep on
   `put`, global cap 10,000), `redisRecordStore.ts` (on the existing `RedisStore` base in `services/redisStore.ts`:
   `SET key json NX PX ttl`, `GET`, `HSETNX`-style write-once; no Lua). Records:
   - `SwapRecord`: `id` (quoteId), `keyHash`, `expiresAt`, `srcChainKey`, `dstChainKey`, `srcAddress`, `intent`,
     `relayData`, `minimumReceived`, `trackedSince?`, `cancelTxHash?`, `cancelSentAt?`.
   - `BridgeRecord`: `id` (bridgeId), `keyHash`, `expiresAt`, `request`, `relayData`, `trackedSince?`.
   - `swap/quote.ts:192,304` and `bridge/prepare.ts:179,213` call `put` (room is checked inside `put`; keep the
     early room check before upstream calls as `store.hasRoom()`).
   - `index.ts`: `openQuoteStore` / `openBridgeStore`, `/health` (`openQuotes`, `openBridges` -> `count`), the
     heartbeat and stop messages (`quotesLostOnRestart`, `bridgesLostOnRestart`, `flushQuoteWrites`). "Open" now
     means "records kept"; reword the `/health` field docs in the README.
2. **States.** `shared/states.ts`: the six states as a discriminated union with `arrival`, `outcome`, hashes;
   `swap/status.ts` `swapState(record, row, now)` and `bridge/status.ts` `bridgeState(record, row, now)`, each one
   `switch` on `row.status` with a `never` default. `whyNotCancellable` moves to `swap/status.ts` unchanged.
3. **EVM check.** `shared/sentTx.ts`: `checkSent(source, txHash)` -> `"ok" | "not_mined" | "unseen" | "reverted" |
   "no_log"`, using `getEvmReceipt` / `isTxKnown` and the three rules in `plan.md`. Keep from `sourceTx.ts` only
   `MESSAGE_TOPIC`, `INTENT_CREATED_TOPIC`, `SEND_MESSAGE_SELECTOR`, `decodeSendMessage`, `HUB_RELAY_ID` (the cancel
   build check uses the last three).
4. **Follow.** `shared/follow.ts` as in `plan.md`, taking a small per-product adapter (`status`, `submit`,
   `submitBody`, `toState`, `refundRelay?`). `swap/track.ts` and `bridge/track.ts` become thin: resolve the record,
   call `follow`, add the swap arrival call. Keep `readWhileWaiting` and `inFlight`.
5. **API clients.** `swapsApi.ts`: map 409; add `getSolvedPacket(fillTxHash)` (`POST /intents/packet`, hub chain
   key, `timeout: 8000`, zod on `status`, `dstTxHash`, `dstChainId`); drop `getHubIntent`. `bridgeApi.ts`: no change
   beyond imports.
6. **Cancel.** Rewrite `swap/cancel.ts` to the two calls in `plan.md` (~120 lines).
7. **Delete.** Read half of every adapter in `shared/sources/` and of `SourceAdapter` (`read`, `seen`, `prunes`,
   `checkSender`, `SpokeEvidence`, `SourceTx`, `ConnectionMessage`); the callers at `quote.ts:172` and
   `prepare.ts:161`; `chain.ts` read helpers; the eight old store files; `sodax.ts` `getHubTx`, `relayPackets`,
   `hubIntentClosed`, `bridgeHubAsset` and what only they use; `services/relay.ts` stays (`tools/solverRelay.ts`, a builder tool, imports it); 19 alert kinds in `alerts.ts` with their budgets.
8. **Decisions (interim).** `swapDecisions.ts` / `bridgeDecisions.ts` `trackDecision` and `cancelDecision` switch
   on the new states, still emitting the old `nextAction` shapes; commit 5 replaces the shapes.
9. **Tests.** Delete the files excluded in commit 1 and that exclude list. New: `recordStore.test.ts` (memory and
   Redis through `__fixtures__/redis.ts`), `states.test.ts` (every row status x flag -> state, both products),
   `sentTx.test.ts`, `follow.test.ts` (no record, other key, first call submits, repeat doesn't, 409, 400 before and
   after the deadline, relay on a spoke only, 401/429 retryable), `swapArrival.test.ts`, `swapCancel.test.ts`.
   Rewrite `__fixtures__/swapBackend.ts` on the record store. Trim track cases from the five mixed files.
10. **Docs.** README: `### Swapping` (track and cancel parts), `### Safety`, the tool tables, `### Errors and
    limits`, `### Operating the swap tools`, env table; `scripts/e2e/swapCanary.ts` + its test and `bridgeCanary.ts`
    follow the new statuses.

Done when: the issue's AC items 1-6 and 11 hold; `rg 'readSourceTx|claimDeposit|handedOver|relayPackets|getHubTx'
src` is empty; the pre-sign tests differ from `4776c64` only in import paths
(`git diff 4776c64 -- src/tools/swapQuote.test.ts src/tools/swapSafety.test.ts src/services/bridge/build.test.ts`).

## Commit 5: `feat!: one flat next action per result`

1. `tools/nextAction.ts`: the four types and builders (`callTool`, `askUser`, `walletSend`, `done`);
   `nextActionSchema.ts` to match, with the two compile-time "every variant covered" guards kept.
2. `tools/decisions.ts`: `stateDecision(product, state)`, one table for both products (nouns from a small
   `WORDS[product]`). `swapDecisions.ts` keeps price, prepare, balance, resolve and `errorDecision`;
   `bridgeDecisions.ts` keeps tokens, preview, prepare. Every `choose` / `provide` / `confirm` / `execute` /
   `external` / `none` call site is converted: list them with
   `rg -n 'choose\(|provide\(|external\(|callRepeated\(|callOnce\(|type: "(confirm|execute)"' src/tools`.
3. `errorDecision`: a retryable failure -> `call_tool` with the same full `args` (the handler passes them) and
   `afterSec`; the server bounds retries by `record.trackedSince` after a send, and before a send by a
   `retryAfterSec` only (nothing is at stake). No `maxAttempts`.
4. `actionTool.ts` `toResult`: text = `nextStep` sentence, blank line, compact JSON. `ACTION_OUTPUT` keeps
   `nextStep` (it is the instruction) and the light `nextAction.type` enum.
5. `src/public/next-action.md` rewritten for four types; resources `sodax://next-action` and `/schema` keep their
   URIs.
6. Delete `__fixtures__/nextActionRuntime.ts`, `nextActionHarness.ts`, `nextActionChecks.ts` and the two runtime
   tests. New `decisions.contract.test.ts`: every state x product yields one of the four types, parses against the
   schema, carries full `args`, and no sentence contains "send it again" without "not" / "never".
7. `scripts/eval/run.ts` (+ `pnpm eval`): a real model through the Anthropic SDK (key from the runner's env, never
   committed), a fake wallet tool, an in-process server with a fake backend; four scenarios (happy path, wrong
   hash, expired quote, cancel); asserts no second send and no loop past N calls; prints a table for the PR.
   Model id from an env var with a current default. Not part of `pnpm test`.
8. README `### Next actions`, tool descriptions in `swap.ts` / `bridge.ts` ("then follow each result's nextAction").

Done when: AC items 7-8 hold, `rg 'retryKey|maxAttempts|onExhausted|onDecline|sameArgs' src` is empty, and the
eval table is in the PR body.

## PR

- Title `feat!: follow sent swaps and bridges from the backend's status`; body `Closes #159`, the breaking
  changes (statuses, `nextAction`, cancel statuses, removed alerts), the accepted risks from `plan.md`, the eval
  table. Hub: after the PR is ready, check `docs/repos/builders-sodax-mcp-server.md` and IF-26 (the MCP no longer
  reads relay packets or the hub for bridges; it now calls `/swaps/intents/packet`) and remind the user.

## Not decided here (ask the user when reached)

- Model and budget for the eval script.
- Whether `tsconfig.contract.json` goes once `tsconfig.test.json` covers it.
- The store's global cap (10,000 proposed, as today's `MAX_QUOTES`).
