---
type: brief
repo: builders-sodax-mcp-server
github: 159
status: Review — PR #161 on development at 12a945d, CI green, waiting for approval
next: approval of #161; staging run (pnpm e2e:canary + manual swap/cancel/bridge); pnpm eval with a key; sodax-sdks docs PR; hub #159 ready (bridge docs, #150 merged), then #164
updated: 2026-12-02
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

## Blocked on

1. #150 merged into `development`, so one PR covers swap and bridge.
2. Backend checks: answered from its code (`plan-evidence.md` → 2); owners only confirm. MPC is out of scope
   (user, 2026-12-01).
3. R0bi7's agreement: reverses ADR 0001 (PR #90) D5's track checks; D3's rebuild stays.

## Next action

The user reviews #161 at `04ed31c`. Real-model `pnpm eval` is still unrun (no key on this machine). When #150 merges:
merge `development` into the branch, retarget #161, and mark hub PR #164 ready (after hub #159). Deferred, not in
#161: one transport for the swap and bridge API clients, and splitting `sodax.ts` by responsibility.

## Settled — do not re-litigate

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
