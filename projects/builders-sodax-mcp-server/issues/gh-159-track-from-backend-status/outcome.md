---
type: outcome
repo: builders-sodax-mcp-server
github: 159
updated: 2026-12-02
related_issues: [147]
---

# GH-159 outcome

Draft PR gosodax/sodax-mcp#161, branch `feat/159-track-from-backend-status`, base `feat/147-bridge-tools` (#150 still
open on 2026-12-02: retarget to `development` by merging once it lands). Head `c730618`, eight signed commits. CI
green (Build and Test, Docker build). Local gates: lint, checkTs with tests, 70 files / 5,369 tests incl. Redis.

Commits: `bd0e85b` typecheck tests · `bda5e1e` shared modules · `dccc3a9` toolset table · `fd7b8b2` follow the
backend's status · `3a051ea` flat `nextAction` + eval · `6a98076` /simplify · `6aecc7e` review round 1 fixes ·
`c730618` review round 2 fixes.

## Review at `c730618` (2026-12-02): 5 findings, fixed in `b105c97`

1. P1 cancel resume asked for a second cancel: a named cancel is now kept on the record as soon as it could be on
   chain (`cancelTxHash`), taken once it ran and was relayed (`cancelTakenAt`, new fact), and dropped only by
   compare-and-delete (`unsetIf`, a small Lua script in Redis) when its own tx proves it isn't one. A call without the
   hash follows the kept one; track's `cancelling` stage now routes to `sodax_swap_cancel`.
2. Retried failures never ended: track bounds them by the record's wait (`follow` returns `stalled`), cancel by the
   cancel wait or `too_late`, and every action tool by a per-call first-failure memo (`actionTool.ts`): 3' before a
   send, 30' after, then `done`.
3. Swap to Bitcoin/Injective called `confirmed`: `executedOnSend` moved to `shared/states.ts`, used by swap and bridge.
4. Eval missed a refused second send: `everyRun` counts every `wallet_send_transaction` call.
5. Eval passed an expired quote never sent: it now needs one send, a track under the new quoteId, and `delivered`.
   Both eval checks have tests that run a misbehaving model.

Gates after: lint, checkTs, 70 files / 5,385 tests with Redis. README and `next-action.md` updated.

## Typed recovery and the rest of `plan-recovery.md` (2026-12-02)

Scope the user chose: items 1 (typed recovery), 2 (shared EVM adapter off the swap module) and 5 (eval split) in
#161; the API-client transport and the `sodax.ts` split deferred. Commits: `fcdee3e`, `7fa9c8e` (step 0: a reported
cancel hash is kept before any fallible read, and never dropped for being unseen), `8350948` and `0b16eda`
(move-only), `0267205`, `0c9fe5d` (typed recovery: `services/shared/recovery.ts`, one decider `tools/errorDecisions.ts`
that checks every call against the connection's real inputs and the post-send policy), `81e5769` (the IntentCreated /
IntentCancelled topic pins had gone with the old track tests: restored, plus `sentTx.contract.test.ts`, run live and
passing), `06a76a6` (/code-review high: 3 important + 2 nits, all fixed). Intended text changes: every failure's
nextStep now starts with its message; the reverted swap tx keeps its "nothing sent" wording through a typed
`nothingSent` fact. `errorDecision` went from one 63-branch function to a small resolve + render pair (not
re-measured).

Hub PR: icon-project/sodax-command-center#164 (draft, base `docs/mcp-bridge-card` = hub #159): card (track from the
service's status, `pnpm eval`, `shared/`, Redis `v2` layout, typed recovery, `sentTx.ts`), IF-13, IF-25, IF-26. Mark
ready after hub #159 and #161 merge. 2026-12-08: hub #159 merged with `main` (`aeacd3b`) and marked ready; #164
merged with it (`fd929f1`) and its Redis line fixed (`8f14c5f`, "replace, mark or drop"). #164 marked ready the same
day (user: ready now), its body saying merge only after #161 merges.

## Metrics, base `4776c64` vs `c730618`

Measured with the TypeScript compiler API (scripts kept only in the session scratchpad). "Branches" = if, ?:, case,
catch, loops, &&, ||, ??.

| Area | Lines | Branches |
|---|---|---|
| All `src`, no tests | 20,112 -> 16,380 (-18.6%) | 2,566 -> 1,911 (-25.5%) |
| services swap + bridge + shared | 8,237 -> 5,177 (-37.1%) | 1,194 -> 660 (-44.7%) |
| stores | 1,451 -> 371 (-74.4%) | 136 -> 31 |
| track + cancel | 1,483 -> 713 (-51.9%) | 351 -> 109 |
| chain readers / source adapters | 1,641 -> 881 (-46.3%) | 256 -> 119 |
| decisions + nextAction contract | 1,982 -> 1,429 (-27.9%) | 289 -> 200 |
| tests + fixtures | 21,288 -> 15,894 (-25.3%) | |

Track statuses 23 (swap 15 + bridge 8) -> 6 shared; status x reason x flag combinations 90 -> 22; cancel 9 statuses
(19 combinations) -> 6 (11); alert kinds 22 -> 3; chain families read after a send 6 -> 1 (EVM); bridge imports from
`services/swap/` 33 -> 0; agent-counting fields (`retryKey`, `maxAttempts`, ...) 131 -> 0. Not reduced: the largest
function, `errorDecision` in `swapDecisions.ts` (63 branches, was 65). Findings on #161 so far: 8 + 9 (own rounds) +
5 (this review): fewer combinations, not zero bugs.

## Not done

(#159's body was updated on 2026-12-02 to match what was built.)

- `pnpm eval` (a real model through four scenarios) was never run: no model API key on the machine. The contract
  follower in `scripts/eval/contract.test.ts` covers the same scenarios without a model.
- No live swap or bridge was signed or sent.
- R0bi7's agreement (reverses ADR 0001 D5's track checks) and the backend owners' confirmation of
  `plan-evidence.md` section 2.
- A third review round was not run (two were asked for). Round 2's fixes were not re-reviewed.

## Decisions made while building (not in the issue)

- A bridge from a spoke is always `final_hop`; from Sonic `confirmed` by the destination tx, except Bitcoin and
  Injective.
- On EVM the tracked tx and a sent cancel are tied to the record by a byte match on the log's data (relay payload,
  cancel call, or intent hash). Stronger than the issue's "holds a connection message".
- One stateless refund relay kept; swap arrival through `/swaps/intents/packet` with the HUB chain key.
- Track and cancel require the id; `chain` argument removed. NEAR `0x` sender refusal kept.
- Records: swap deadline + 40', bridge 80' from prepare; cap 10,000 per store, no per-key cap.
- `@anthropic-ai/sdk` 1.13.0 added as a pinned dev dependency for `pnpm eval`.

## Findings in other repos (context repo only, not raised anywhere)

- sodax-sdks: `waitForIntentDelivery({chainId: dst})` asks the relay under the destination's id; a live read showed a
  fill's packets only under the hub's id.
- sodax-backend: swap status drops `intentCancelled` once a row is abandoned for a non-solver reason; bridge
  `executed` to a spoke is the hub tx, with no last-hop or `HookFailed` watch.

Earlier note (superseded by #164 above): to check when #161 is ready for review: the repo card (tools, statuses, Redis keys, `pnpm eval`) and IF-26
(the MCP no longer reads relay packets or the hub for bridges; it now calls `/swaps/intents/packet`).
