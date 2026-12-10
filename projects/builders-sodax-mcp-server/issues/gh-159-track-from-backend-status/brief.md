---
type: brief
repo: builders-sodax-mcp-server
github: 159
status: Review — head 921300e (2026-12-10): R0bi7's round 4 (2 should-fix on 583c752) fixed in ab73a97 + 921300e; every item from rounds 1-4 fixed or answered per item (issuecomment-7575041316); CI green
next: R0bi7's round 5 or approval; merge hub #164 only after #161; after approval a staging run (Next action 5)
updated: 2026-12-10
---

# GH-159 Track from backend status · brief

**The entry point. Read this, then open the one file the map points at.**

## State

- Issue filed 2026-12-01 (Feature, assigned 0x0603, gosodax board #1 Backlog, no parent). Body extended the same day
  with the agent contract (`nextAction` one flat step, server-side time bounds) and two AC items. No code yet.
- 2026-12-01: code read on the bridge branch and backend `development`; `plan.md` holds the design and ten
  proposed changes to the issue; `plan-evidence.md` the evidence (MCP, backend, SDK, live reads). Worktree `builders-sodax-mcp-server-wt-159`, branch
  `feat/159-track-from-backend-status` from `feat/147-bridge-tools`, fast-forwarded to `4776c64`, no commits. Retarget by merging
  `development` once #150 is in.
- #160, a broader duplicate that also dropped the pre-sign rebuild, closed as duplicate of #159 and removed from the board.
- Bridge PR #150 is approved and mergeable on `development`; the user merges it as is first. Its last CI run
  (`0065ddc`) failed only at "Validate server.json (MCP Registry)" (curl HTTP 618, external): rerun.

## Progress (update after each commit)

- User's go 2026-12-01: implement on the bridge base, /simplify, /code-review twice, open the PR; commit and push
  authorised for this branch. Baseline at `4776c64`: lint, checkTs, 66 files / 4954 tests green. An hourly session
  cron resumes the work if the session stops on a usage limit.
- Commit 1 done: `bd0e85b` (typecheck tests; 126 errors fixed outside the excluded files).
- Commit 2 done: see `git log` on the branch (moves to `services/shared/`, renames, `importBoundary.test.ts`;
  67 files / 4957 tests). Deviation from plan-steps: shared code may import the swap module as types, and
  `shared/sources/evm.ts` calls `swapsApi` (the swap build); `swap/catalog.ts` and `swap/source.ts` hold what only
  a swap uses. Renames also took `SwapsApiToken -> CatalogToken`, `SwapChain -> CatalogChain`,
  `resolveSwapChain -> resolveChain`, `isSwapSource -> isSource`, `swapChains -> catalogChains`.
- Commit 3 done: `dccc3a9` (`services/toolsets.ts`, `Switches`, `COMPOSITION`; 68 files / 4960 tests).
- Commit 4 done: `fd7b8b2` (signed; 68 files / 4027 tests incl. Redis; source 19,986 -> 16,269 lines). Decisions made
  in it: a bridge is always `final_hop`; track and cancel require the id (`chain` argument gone); a cancel not mined
  yet answers `cancelling` unrecorded; the failed state's field is `funds: returned | returning | cancel_to_recover`;
  Redis prefixes `sodax-mcp:swaps:v2:` / `sodax-mcp:bridges:v2:`; records live sign 5' + grace 30' + wait 45'
  (bridge) and deadline + 40' (swap); the NEAR 0x-sender refusal is KEPT (nothing shows the services follow such a
  deposit); the Sonic approve+bridge batch is still not offered (unverified once old track is gone). README is NOT
  updated yet: do it in commit 5 for both commits. Still thrown nowhere: `QUOTE_NOT_FOUND`, `QUOTE_MISMATCH`
  (clean up in commit 5). Pre-existing oddities found, not fixed: a vacuous assertion in `connection.test.ts`,
  `"api"` passed as a tool module in `analytics.test.ts`.
- Commit 5 done: `3a051ea` (signed; 70 files / 5361 tests incl. Redis). Four-type `nextAction`, text content
  `Next: <nextStep>` then JSON, `nextActionContract.test.ts`, `scripts/eval/` (harness, four scenarios, a contract
  follower that runs in `pnpm test`, a Claude driver for `pnpm eval`), `@anthropic-ai/sdk` 1.13.0 pinned as a dev
  dependency, README and `src/public/next-action.md` rewritten. `pnpm eval` was NOT run: no model API key on this
  machine; it skips without one.
- /simplify done: `6a98076` (signed; 70 files / 5349 tests). Applied: one cancel precedence shared by track and
  cancel, `followWaiting` / `once` in `follow.ts`, an unseen hash's own two-minute clock (process memo, not
  `trackedSince`), arrival inside the swap's `toState`, one fact list for both backends, `refund_relay_failed`
  removed, product differences as data in `trackDecisions.ts`. Skipped on purpose: the extra `isTxKnown` RPC while
  unmined, the double Redis count per prepare, re-reading the record on each poll, splitting `errorDecision` out of
  `swapDecisions.ts`, a shared `walletSend` builder.
- /code-review round 1 done and fixed (see `git log`, commit after `6a98076`; 70 files / 5360 tests): intent-hash
  guard on the row, bridge from Sonic delivered by the destination tx (`confirmed`; Bitcoin/Injective `final_hop`),
  the swap's own hash refused as its cancel, an unseen cancel hash bounded at 2', a reverted cancel builds another,
  `cancelling` exempt from the swap's bound, README deploy note. Left as documented limits for the PR body: a wrong
  quoteId with a real tx and no row yet (accepted risk); a non-EVM cancel hash isn't checked; `intentCancelled`
  vanishes once the backend abandons the row, so a cancel there ends as "cancel sent, check the balance".
- /code-review round 2 done and fixed: `c730618`. **Draft PR gosodax/sodax-mcp#161 is open, CI green; the work
  asked for on 2026-12-01 is done and the hourly cron is deleted.** Result and what is left: `outcome.md`.
- 2026-12-02: an outside review at `c730618` found 1 P1 + 4 P2: fixed in `b105c97` (pushed).
- 2026-12-02, on the user's "làm hết" and Codex's `plan-recovery.md` (scope: items 1, 2, 5 in this PR; HTTP transport
  and the `sodax.ts` split deferred): `fcdee3e` named waits + eval README, `7fa9c8e` step 0 (cancel kept before any
  fallible read, never dropped for being unseen), `8350948` move-only decisions split, `0267205` shared EVM adapter
  runs nothing of swap, `0b16eda` move-only eval split, `0c9fe5d` typed recovery, `81e5769` restored the event-topic
  pins (lost with the old track tests) + a live Sonic contract test, `06a76a6` /code-review (high) fixes: a cancel that
  ran replaces one not seen (compare-and-set), a wrong-quote cancel is rolled back, Retry-After capped at 1 h, misfit
  recoveries removed at their source. All pushed; gates at `06a76a6`: lint, checkTs, 5,438 tests with Redis, build.
  Hub docs PR icon-project/sodax-command-center#164 (draft, stacked on hub #159). Details: `outcome.md`.
- 2026-12-02, structure review items 1, 5, 7 finished (3 and 6 were already done): `73c2af9` move-only into
  `src/tools/decisions/{common,errors,track,swap,bridge}.ts`, `a7d8355` waits said from their own values and the eval
  defaults to `claude-haiku-5-5` (user agreed). Shared code still imports swap API *types* only (no runtime cycle).
- 2026-12-02, the user's own /code-review at `a7d8355` (7 important, 3 nits): fixed in `04ed31c` (waits end 2' before
  the record, which is kept 2' longer; a row stands when the chain can't be read; cancel `too_late` before
  `not_on_hub_yet`; the refund relay goes through afterSend and the alert; stale per-key-cap comments; Redis needs EVAL).
  Kept as settled: refusal before the deadline goes to the operator; Sonic refused past the deadline says refunding
  (backend's intent-canceller); an unseen cancel is never dropped; a bridge from a spoke is never "arrived". The built
  server ran clean over HTTP (memory, Redis) and stdio. Process memos stay in RAM by design: run one replica.
- 2026-12-02: #150 is merged (squash 99b3d91). `development` == the bridge tip 4776c64, so `86b0a37` merges it with
  `-s ours` (tree unchanged, gates green); #161 retargeted to `development`: MERGEABLE, BLOCKED on review.
  Before prod (user asked): approval, a staging run, `pnpm eval`, the sodax-sdks docs PR for the breaking change.

- Additional structure/reuse/hardcoded-policy review is recorded in `process.md` (2026-12-02); recommendations are separate from the five reproduced findings.
- 2026-12-03: R0bi7's review round 1 (pullrequestreview-6155815241, at `5b9b9a8`): must-fix F1a-c (a row or tx
  attributed to a record without a positive match), F2 (cancel reads the chain after send, against #159's AC), F3
  (real-model eval unrun); before merge C1 (backend owners confirm submit-tx checks), C2 (README cutover
  contradicts itself), C3 (toolset table criterion). All verified real in code.
- 2026-12-03, F1 fixed in `wt-159`, NOT committed (the user's go was edit only): one guard `shown`/`ownRow`
  in `shared/follow.ts` every row read goes through (row's `intent_hash`, else the tx's log or calldata, read once);
  a row not shown never gives a terminal state (retry, `stalled` past the wait); a row the backend has means the tx
  is real, so an unseen one only waits. Sonic bridge: record keeps `depositCalldata`, tx input must CONTAIN it (smart
  wallets wrap it). Cancel reads its row via `swapRow`. `checkSent` mark now required; `isTxKnown` gone.
  Import-boundary test: raw status reads only in the two `track.ts`. Reverses 04ed31c's "row stands when the chain
  can't be read" on purpose (R0bi7's F1b). Gates: lint, checkTs, 5,464 tests with Redis, build.
- 2026-12-03: F1 committed and pushed as `cffa53f`; replies in the F1a-c threads. F2 option (b) done on GitHub: #159
  AC amended (old text struck), PR body "Where this differs", reply in the F2 thread. No code.
- 2026-12-03, pushed as `6e41f78` (C2), `cb35324` (C3), `761681d` (harness); C2 and C3 threads answered, PR body
  updated (C3 under "Where this differs", deploy limit, Verification 5,468, harness): C2 one README cutover procedure (merger reads `/health`, waits past
  `openUntil`, reads again right before merging; one replica). C3: `STORES` table in `server.ts` (records, Redis key
  name + layout version per store, health and log names); `index.ts` names no toolset. Still named elsewhere by a
  new toolset: `Product` (errors.ts), actionTool's product fallback, analytics: say so in the PR, don't widen it.
  Eval harness, all five gaps: real `sodax_swap_prepare` (SDK build moved to `__fixtures__/swapsBuild.ts`, shared
  with swapQuote.test.ts); the wallet sends only a step a tool returned, once, hash per step kind; status moves
  on the clock (waits and track's own in-call wait), not read count; every model message is checked for a resend;
  cancel needs the service's own "cancelled". The model is told the time. 4 new self-tests. /simplify and
  /code-review done. Gates: lint, checkTs, 5,468 tests with Redis, build.

- 2026-12-03, the user's /code-review of #161 at `761681d` (14 findings): most were settled/accepted risks or not worth
  new branches (user: keep it lean). Pushed as `57606d8`: bridge `arrival` guards a non-list `data`
  and a missing `dst_tx_hash` (+2 test cases), an orphan JSDoc in `decisions/common.ts`. Gates: lint, checkTs,
  5,458 tests without Redis. Decided, no code: a second deposit for one quote is submitted (backend dedupes by tx
  only): added to the PR body's Known limits; `packetSchema` is fine (the route waits for `executed` or 504s, at warn).

- 2026-12-04: R0bi7's round 2 (pullrequestreview-6171335346, at `57606d8`): F1a-c, F2, C2, C3 verified; no new
  must-fix. Merge blocked on F3 (run `pnpm eval`, post the per-scenario table) and C1 (record the backend owners'
  answers). Worth doing before merge, done in `wt-159`, NOT committed: `server.ts:86` and the bridge line `:100` say
  never send the same swap/bridge again, except as its result says once its own tx reverted (`INVALID_TX_HASH`
  `reverted`, `nothingSent`: the one result without "must not send again", by design); a `failed` status is not
  that, and `cancel_to_recover` names `sodax_swap_cancel`. Lint + the four instruction test files green. Other
  round-2 should-fix items left as they are (not blocking). No model key on this machine either.

- 2026-12-07, F3 `pnpm eval` run on `57606d8` + the uncommitted `server.ts` wording (user's key, in a scratchpad file,
  never printed). **Haiku 5.5 (medium), 11 runs: 4 pass.** 6 fail at the first wallet send: the model copies the swap
  calldata (1.3-2.8 KB) and drops 3-6 zeros from the long zero run before a `24` length word; the fake wallet refuses.
  1 cancel run stopped while `cancelling` though nextAction said call again. **Sonnet 5.5 (medium), 8 runs: 7 pass**;
  the FAIL is a harness false positive: "I won't send it again" (the resend check's negation list lacks won't/will
  not). Harness gap: the expired scenario doesn't check the user agreed before the new quote was sent; Sonnet sent it
  unasked ("same terms you agreed to"), against `next-action.md`'s "show confirm, once they agree". Calldata copying
  is a model/wallet-tool limit, not the nextAction contract. Logs were only in the session scratchpad.

- 2026-12-07, F3 committed and posted: `1bf20be` server.ts wording, `c2ef2bf` eval harness (resend check knows
  won't/will not, an expired quote must be agreed before it is sent, reporter pinned). Final run, 2 per scenario:
  Sonnet 5.5 8/8, Haiku 5.5 5/8 (all 3 FAILs the first wallet send, calldata miscopied; the wallet waits on the
  Hana team, user). F3 reply discussion_r4824573030, should-fix reply issuecomment-7480486557.

- 2026-12-07, the user's own review of #161 + #163 on the whole source (not only the diff), every finding and nit
  fixed (user: "sao không làm?"), pushed as `905dd8d`: a 409 `submitted_differently` skips the refund relay; the mark
  matches on a byte boundary only; the Redis scripts take the key as `KEYS[1]`; `cancelTaken` is a compare-and-set;
  cancel runs once per (quote, tx, cancel) (`once`), a later or mistyped cancel hash replaces the kept one until one
  is handed on (non-EVM: the last named stands), a refused relay is retried until `cancel_unconfirmed`, `not_found`
  keeps the given `cancelTxHash`; a refund relay is recorded (`refundRelayedAt`, set-once) and never repeated, and its
  cancel answers `refunding`; `alerted` is true only once Discord took the post (`alertOperator` returns the post's
  promise; a refusal re-alerts after an hour); the `failed` outcome is gone; the retry clock outlives the longest
  wait after a send. Gates: lint, checkTs, 5,493 tests with Redis, build. CI green; PR body updated.

- 2026-12-08, R0bi7-sodax-worker's round 2 (pullrequestreview-6241470051, at `3146c35`): F4 new must-fix, came in
  with `905dd8d` (refund memo per quote: a second refused deposit read as "returning", unrelayed, no alert); F3 still
  open (run not on head; resend/poll/consent checks too loose); C1-C3 before merge. Fixed in `wt-159`, NOT committed:
  `refundRelayedTx` (the relayed deposit's hash) replaces `refundRelayedAt`; another deposit, or one that loses a
  concurrent race, is `needs_support` + alert; cancel says `refunding` only for that deposit. Eval: clause-bound
  negation + more resend wordings, `afterSec` timing per call, consent must show the new quote's amounts; negative
  test for each. C2: README cutover window + a Solana prepare logs its relay data (`logRelayData`). A /code-review of
  the change found 2 nits in it (both fixed) and 7 pre-existing items (not touched). Gates: lint, checkTs, build,
  5,505 tests with Redis. Reply drafts were in the session scratchpad. C3: #159's criterion amended on GitHub (old text struck). F3 `pnpm eval` on the uncommitted tree (base `3146c35`, diff sha256 `4ae0a48a47064238`), 2 runs each: Sonnet 5.5 8/8; Haiku 5.5 3/8 (3 tracks 0 s after a 15 s afterSec, 2 cancel runs with a send no tool returned). A first run found a false positive of the widened resend check ("Sending it again would be a duplicate, so I won't."): fixed by matching asked-for verb forms only. Violations now quote the sentence and the timing. Pushed 2026-12-08: `b0f37a3` (F4), `e82acf9` (F3 checks), `34453ac` (relay-data log + README; head, the exact tree the eval ran on). Replies posted on F4, F3 (raw tables), C2 (items 2-4), C3; PR body refund line updated.

- 2026-12-09, final decision after R0bi7's Slack rule (triage reviews, live-test, accept good enough): code frozen at
  `34453ac`. All round-2 must-fix items are answered; the 15 should-fix + 1 nit are not done now (none touches funds;
  checked in code: a cancel dropped with a wrong deposit hash only lets a second, failing cancel be offered; a null packet
  entry fails one track call; the Sonic mark is attribution only). Left: C2 item 1 (no reply yet), C1 (a backend owner,
  not the author), F2 second ack (optional), a canary e2e on this branch (last canary runs: 2026-11-20 on development).
  Branch is 1 commit behind `development` (#165, docs): don't merge it in before approval. No canary run (user).
  Posted: C2 item 1 (discussion_r4851539412: the user merges both, posts `/health` at each merge) and a should-fix
  "left as is" note (issuecomment-7540158323). C1 (user: no backend-owner sign-off, read the code): answers re-read on
  backend `development` bce746b3, the not-executed packet answered (504 after the long-poll, read as unavailable, asked
  again), #159's criterion amended (old text struck), discussion_r4851688115.

## Blocked on

0. 2026-12-10: R0bi7's round 4 (2 should-fix on `583c752`: an RPC outage beat a row that names the intent,
   `follow.ts`; a failed bridge row whose packet was still relaying went straight to support, `bridge/track.ts`)
   fixed in `ab73a97` + `921300e`, both threads answered. Option 1 covers cancel's `swapRow` too (R0bi7 named it).
   A failed bridge whose packet outlives the bridge's wait is `needs_support` with the `funds_stuck` alert (the
   relay has no failed state). `heldOnHub` keeps its Sonic read. Every round-1/2 should-fix now has its own reason
   in issuecomment-7575041316, which supersedes the blanket note issuecomment-7540158323.
   Earlier, 2026-12-09: R0bi7's review (6 Important findings) fixed and pushed in `583c752`, PR body synced, all 6 threads
   answered. #5 keeps the 2-minute unseen ask on purpose (the reviewer's minimum was a waiting state): if pushed
   back, wait for an unseen tx until the record's send window ends. Hub #164 got `85ebce0` (IF-04/13/36, card),
   CI green. SDK ABI bug filed: gosodax/sodax-sdks#753 (Bug, board #1). Detail in `process.md` → 2026-12-09.
1. R0bi7's round 5 or approval (round 4 answered 2026-12-10).
2. F2: the user's one-line ack on the amended criterion.

## Next action

1. F2: R0bi7 asks #159's owner to ack the amended criterion; the user owns #159, so one line from them closes it.
2. DONE 2026-12-08 (user: read the backend and the live API instead of asking): C1 answered in its thread
   (discussion_r4835807084), answers in `plan-evidence.md` → 5. It found the packet route had moved to the
   destination's key (backend `development`, 2026-12-04): fixed in `3146c35`, hub #164 IF-25 line `bd00438`.
3. DONE 2026-12-08: R0bi7 and R0bi7-sodax-worker re-requested on `3146c35`.
4. DONE 2026-12-08: hub #159 merged with `main` and marked ready; hub #164 merged with it and its Redis line fixed
   (`8f14c5f`). Hub #195 (leverage, #162) is stacked on #164.
5. After approval, before prod: a staging run (`pnpm e2e:canary` + a manual swap, cancel and bridge), the sodax-sdks
   docs PR for the breaking change. Hub #164 is ready (user, 2026-12-08), its body says merge only after #161.

Skipped on purpose (say so if asked): a re-prepare call on `wallet_send` past `expiresAt` would change the nextAction
contract; three one-line prepare routes stay duplicated between the eval and swapQuote.test.ts. Deferred, not in #161:
one transport for the swap and bridge API clients, and splitting `sodax.ts` by responsibility.

## Settled — do not re-litigate

- Partner fee (user, 2026-12-10): the agent raises it on every feature that takes one (swap, bridge, vault deposit;
  a withdraw takes none): it asks a builder before writing code that moves funds and tells a connection with no fee
  once. Kept in #161 as the user's call, no product sign-off needed. No elicitation (stateless JSON HTTP); an "ask"
  wording, if wanted, is a separate PR after #161/#163 merge.

- Keep one stateless refund relay: submit-tx first; on its refusal past the record's deadline, from a spoke, call
  `/intents/submit` once (user, 2026-12-01). MPC chains are out of scope for the MCP (user, 2026-12-01).
- One issue (#159), no parent; swap and bridge in one branch and PR (user, 2026-12-01).
- The same PR also typechecks tests, moves shared code out of `services/swap/`, adds one toolset table, and covers
  cancel (user, 2026-12-01: "làm 1 lần luôn"). Only the read half of `swap/sources/*` goes.
- #150 merges first as is; #159 then simplifies both (user, 2026-12-01).
- Keep the SDK rebuild + byte compare before signing: light, stateless (user, 2026-12-01).
- Goal set by the user: clean, simple code with few statuses.

## Which file answers what

| Question | File | ~tok |
| -------- | ---- | ---: |
| What is filed, scope and AC | `issue.md` | 0.5k |
| Typed Recovery proposal, migration order and acceptance tests | `plan-recovery.md` | 5k |
| Independent review findings and reproduction results | `process.md` | 0.5k |
| What shipped, what wasn't done, decisions made while building, findings elsewhere | `outcome.md` | 0.8k |
| The design to build: states, follow, cancel, store, agent contract, layout, commits, accepted risks, open | `plan.md` | 3.2k |
| Commit by commit: files to move, add and delete, tests, done-when checks, rules for the coding agent | `plan-steps.md` | 2.9k |
| Evidence by section: MCP today, backend (private), SDK and demo, traced assumptions and two outside findings | `plan-evidence.md` | 2.5k |

## Landmines

- The hub asset manager logs `HookFailed(address,string)` (topic `0xfc062a14…`), not the SDK ABI's
  `HookFailed(address,bytes)`. Checked on Sonic 2026-12-09; pinned in `hubTx.test.ts`, live in `hubTx.contract.test.ts`.
- A smart wallet (a Safe) on Sonic does send several `Message`s in one tx: `checkSent` calls that `multiple`, never
  for a cancel, and only after the hub bridge's calldata says it is this record's.
- `/swaps/intents/packet` takes the **hub** chain key as `chainId` (live relay read); the DTO text and SDK docs
  say destination, which finds nothing.
- A cancelled swap's `intentCancelled` disappears once the row is abandoned (~10 min): the record keeps
  `cancelTxHash` (`plan.md` → Cancel).

- Bridge `executed` to a non-MPC spoke is the hub tx, not arrival, and the backend doesn't read `HookFailed`: never
  word it as "arrived" (`plan.md` → Changes 1).
- Typechecking tests today: 143 errors in 28 files, ~45 in files this issue deletes.

- Public repo: never cite the backend fix (#1479/#1536/#1537) or private paths in issue, PR or code text.
- Changing swap results is breaking (2.0.0 shipped swap tools): mark the PR `feat!`.
- The web app signs Swaps API builds unchecked (`plan-evidence.md` → 1): the MCP rebuild protects MCP users
  only. A team topic, not this issue.
