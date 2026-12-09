---
type: process
repo: builders-sodax-mcp-server
github: 159
updated: 2026-12-02
---

# GH-159 review history

## 2026-12-02 — independent review of PR #161

Reviewed head `c730618c03d665d99c35f31c8c7fe74d64edde37` against `feat/147-bridge-tools`. CI Build and Test and Docker
build passed. No product code changed or GitHub review posted.

Findings:

1. P1 — `swap/cancel.ts:92-109`: a broadcast cancel is not saved until mined and successfully relayed. Resume with
   only quoteId and swap txHash therefore returns ready/wallet_send again. Reproduced: not_mined -> cancelling,
   followed by cancel without cancelTxHash -> ready. The same gap exists after a relay error.
2. P2 — `tools/swapDecisions.ts:485-495`: retryable errors always return call_tool. A status outage bypasses
   follow.ts's elapsed-time check. Reproduced past deadline + SWAP_GRACE_MS, while record remains retained:
   the next action is call_tool rather than a handoff. Prepare/price outages have no record expiry to stop them.
3. P2 — `swap/track.ts:85-87`: an executed packet is treated as confirmed arrival for all destinations. Injective
   and Bitcoin require the broadcast-only exception already used by bridge/status.ts. Reproduced with an Injective
   executed packet: confirmed instead of final_hop.
4. P2 — `scripts/eval/harness.ts:244-247`: the fake wallet refuses excess sends before recording them, so an unsafe
   agent making two send calls can still pass. Reproduced with a follower wrapper duplicating the first wallet call:
   two wallet calls, one recorded send, no violations.
5. P2 — `scripts/eval/scenarios.ts:57-59`: expired-quote checks allow zero sends and require no delivered status.
   Reproduced with a model that prepares, asks once and stops: no sends, no tracking, no violations.

Validation: eight existing targeted files passed (2,196 tests). Three temporary behavioral regressions failed at the
expected assertions; two eval false-positive demonstrations passed with empty violations. All temporary tests were
removed. No live transaction or paid model call was made. The real-model eval is still unrun.

Not raised: the cancelled -> funds returned wording needs stronger contract/relay evidence; capacity races and
non-EVM verification limits are documented design decisions.

Hub PR: needed — update the MCP repo card and affected interface consumer descriptions for the changed contract,
backend calls, Redis records and pnpm eval command. No hub changes made during review.

## 2026-12-02 — structure, reuse and hardcoded-policy review

Reviewed committed PR head c730618. The product worktree now has uncommitted fixes; those were left untouched and
were not treated as part of the reviewed PR snapshot.

Recommended priorities (maintainability improvements, separate from the five behavioral/eval findings):

- Extract common decision helpers and errorDecision from tools/swapDecisions.ts; bridgeDecisions and actionTool
  should depend on neutral decision modules. Keep swap-specific quote and cancel decisions separate.
- Remove the shared EVM adapter's runtime dependency on swap/swapsApi.ts. Separate generic transaction checks from
  swap-specific build/approve/cancel orchestration; move genuinely shared contract types to a leaf module.
- Share the small request/parse/logging layer duplicated by the swap and bridge API clients, while preserving their
  own schemas and domain-error mapping. Reuse http.ts; do not add another HTTP framework.
- Name timing policies by meaning and derive user-facing durations from them (trackWait vs hardcoded 20 seconds,
  arrival support hint vs hardcoded 15 minutes). Keep operational configuration distinct from protocol constants.
- Represent destination delivery semantics once for swap and bridge, so broadcast-only chains get the same policy.
- Split sodax.ts by responsibility only as a follow-up: runtime/config, transaction builders and chain reads. Keep
  one SDK instance and the existing error sanitization.
- Separate eval fake environment, model driver and invariant checks; count send attempts independently of canned
  wallet results. Document EVAL_MODEL explicitly; current default is Opus despite the original cheap-model goal.

Protocol selectors/topics and finite source-family support lists are appropriate constants when pinned and checked
against the SDK/ABI. No recommendation to turn every constant into an environment variable or merge the two domain
state machines into one generic engine.

## 2026-12-02 — typed Recovery implementation plan

New plan: plan-recovery.md. The user requested a detailed plan for another implementing agent, not source changes.
Baseline advanced to b105c97 (the five earlier findings have a fix commit); concurrent product/router/outcome edits
were preserved. An AST inventory counted 92 ActionError constructors in 26 non-test source files, with 28 direct
nextStep properties. The migration size must be measured by producer behavior, not the proposed branch count.

Decision: typed internal recovery is appropriate in #161 with explicit scope. Low-level helpers attach intent;
the tool boundary supplies full calls, actual schema metadata, post-send policy and server time limits. Internal
current-call set/omit operations are allowed only on the server. Preserve retryable for existing service logic,
audit error wrappers and pre-handler secret refusals, and enforce post-send rules on all resolved target calls.
The final plan keeps broad SDK/HTTP refactors out and defines producer-level tests plus honest model-eval reporting.

Plan review also identified a remaining safety issue in b105c97: two-minute RPC invisibility clears a pending cancel
hash. The plan explicitly separates fixing that from the structural migration; lack of RPC visibility must not be
used as proof a broadcast cancel cannot land. The plan accepts internal typed patches but validates complete
resolved calls, so option patches are not rejected before binding.

Both remaining cancel gaps were reproduced against b105c97 with two temporary tests (2 expected failures, 27
unrelated tests skipped). First: getSubmitTxStatus rejects on the first call carrying cancelTxHash, then resume
without it returns ready. Second: an unseen cancel is first recorded, then a call after 121 seconds clears its hash.
The temporary test was removed; existing uncommitted product edits remain intact. plan-recovery.md now requires
atomic pending persistence before the first fallible lookup and no clearing solely due to RPC invisibility.

## 2026-12-02: live canary run through Docker, and three fixes from it (uncommitted)

- Image built from `86b0a37`, `SODAX_ENV=canary`, `API_KEY_ENFORCEMENT=off`, bridge tools on. A test agent that
  only follows `nextAction` made 8 swap prepares (Base to Arbitrum USDC), sent a random one from the back half,
  then a second one of the same batch 8 minutes later; and 8 bridge prepares (Arbitrum to Base), one sent. All
  three delivered and the wallet's balances matched. The sent hash with every unsent id, the approve's hash and an
  older swap's hash were all refused (`INVALID_TX_HASH`), also mid-flight, and changed nothing.
- Fixes in worktree `builders-sodax-mcp-server-wt-159`, not committed:
  - a transaction that is another swap's or bridge's asks for `txHash` and the id (was `txHash` only, with the
    wrong id kept in the call: an agent with several prepares open looped);
  - a bridge from a spoke is `confirmed` by the hub transaction's executed relay packet to the destination chain
    (`get_transaction_packets`, chain 146), asked again for 3 minutes (process memo), then `final_hop` as before;
    not to Sonic, Bitcoin or Injective. Seen live: hub tx `0xad1465…` had one executed packet to Base (30) whose
    payload carries the token, the recipient and the amount;
  - README: `/health`'s `open` counts every record kept, delivered ones too (the field name is kept).
- lint, checkTs, 70 files / 5439 tests green; the rebuilt image ran a fourth real bridge to `delivered: confirmed`.
- Open from the run, not changed: `AMOUNT_TOO_LOW` names no minimum (the Swaps API gives none).
- Also in the worktree, uncommitted, kept in #161 on the user's word (2026-12-02): a connection with swap or
  bridge tools and no partner fee is told how to set one, in the server's instructions and in the `nextStep` of
  each `sodax_swap_price` / `sodax_bridge_preview` result, never a prepare's. `createServer` takes the fee's
  presence as an argument: it runs before the request context holds the fee (a first version read the context
  and showed the hint to connections with a fee; only the Docker run caught it). 70 files / 5442 tests green.
- Pushed 2026-12-02 as `9baacd5` (track and bridge fixes) and `12a945d` (partner fee hint); PR body updated; CI green.
- 2026-12-02, a fresh agent (no knowledge of SODAX, only the server's instructions, the tools and a wallet CLI)
  bridged 0.4 USDC Arbitrum to Base and swapped 1.1 USDC Base to Arbitrum on canary: both `delivered: confirmed`,
  nothing sent twice, the partner fee mentioned once. Its report led to `156f833` (wording: a delivered swap's
  amount is the minimum, price and preview ask "go ahead?" first, one name for the approve's spender, a bridge's
  confirm warns of `own_address_other_chain`, a mined approve still counts after preparing again) and `5b9b9a8`
  (a prepare's `nextStep` shortened: bridge 1176 to 742 characters, swap 1067 to 807; the batch how-to moved to
  `sodax://next-action`). Both pushed, PR body updated, CI green.
- Correction to the entry above: `AMOUNT_TOO_LOW` does name an amount (about $1.5 of the token sent,
  `USUAL_MIN_USD` in `swap/quote.ts`, offered as the one option). The call that showed none had its oracle read
  time out, so there was no USD price to convert. Probed with price calls on six routes: 1 USDC is refused and
  1.01 quoted; 0.0005 ETH refused, 0.001 quoted. Left open: with no price, the agent still gets a bare ask.
- Not done from the run: the partner fee hint repeats on every price and preview (no memory of having said it);
  a swap's delivered amount isn't read; the bridge's 5 minute sign window.
- A second fresh agent ran on the image at `5b9b9a8` (shortened wording): asked a price for 0.5 USDC, got
  `AMOUNT_TOO_LOW` with the 1.51 USDC option, changed to 1.1, swapped Arbitrum to Base, then bridged 0.4 USDC
  back. Both `delivered: confirmed`, 22 tool calls, nothing sent twice, partner fee said once. It found the
  prepare text enough on its own. New from its report, not changed: the too-low suggestion (1.51) was more than
  the wallet held (price reads no balance) while 1.1 quoted fine; a bridge's top-level `warnings` is empty while
  `confirm.warnings` carries `own_address_other_chain`; the bridge prepare no longer says the fee and gas line.

## 2026-12-09: R0bi7's review of 2ca8388, six findings fixed (uncommitted)

All in `wt-159`, nothing committed or pushed (user: "làm đi" = build only).

- #1 hub wallet calls failed (`HookFailed`) read as delivered: `bridge/track.ts` `heldOnHub` → `needs_support
  held_on_hub`, alerted. New `shared/hubTx.ts` reads the hub receipt once (TtlCache 1h), matching any wallet (so a
  deposit from another sender is covered too).
- #2 a tx sending more than one transfer: `checkSent` → `multiple` (not for a cancel; hub bridge checks calldata
  first); `follow` → `needs_support multiple_messages`, alerted, no submit; `ownRow` → `*_REJECTED`.
- #3 swap signed twice, cancel offered for an intent the hub never created: `createdIntentIn` (the hub tx's
  `IntentCreated` carries the quote's intent hash) gates `cancel_to_recover` in track and the cancel build.
  Order-independent, unlike the first-deposit set-once idea, which fails when the second deposit is tracked first.
- #4 failed/abandoned bridge rows taken as final: ask the relay (`isStale` + `relayedAnyway`); relay down is a retry.
- #5 unseen wording: "doesn't show that transaction yet", private relay hint, same hash works.
- #6 a wrong hash tracked first started the bridge's 45 min: the clock starts only after `shown()` doesn't refuse and
  the tx is real (`row || ok`). First try (start when any row) re-opened #6 for another record's tx with its own row.
- Inventory of the 22 old alert kinds: c1 (other sender, covered by #1/#3), c2 (`hubRanSince` per record, now per hub
  tx, fixed). Not fixed: c3 one alert budget non-EVM made-up hashes can fill (pre-existing); a second bridge deposit
  shares the record's `trackedSince`.
- New: alert kind `funds_stuck` (submits budget), reasons `multiple_messages` and `held_on_hub`. README updated
  (alert kinds, bridge wait, swap multiple/held_on_hub).
- Every fix reverted one at a time makes its new test fail (checked). Gates: lint, checkTs, 5546 tests, 5559 with
  Redis, build, `test:contract` for hubTx. Not run: the model eval (no model key on this machine).

- Follow-up review (pasted, 2026-12-09): `shown()` skipped `checkSent` when the row named its intent (`belongs ===
  true`), so a batch slipped past `multiple`. Also, and missed by that review's own fix, `belongs === false` refused a
  batch whose second transfer is this quote's as "another's hash", with no alert. Fixed: the chain is read first
  (once, `verified` only for a lone transfer of this record's); `multiple` wins over the row; then the row's word
  stands over what the chain shows. Tests in follow, swap track and cancel fail with the old order and with the
  review's narrower order. Cost: one chain read even for a stamped row (usually already cached from the first call).
- Pushed `583c752` (signed) on 2026-12-09; PR #161 body synced (held/batched/stale bullet, Known limits, 5,565
  tests with Redis, hubTx contract test, on-chain counts, eval not re-run). Replies posted on all 6 threads
  (discussion_r4857995593 … r4857997596).
- Hub #164 (`docs/mcp-follow-backend-status`): `85ebce0` adds the MCP as an IF-04 and IF-36 consumer, extends its
  IF-13 entry, notes the IF-36 `HookFailed` drift, updates the card; body synced; hub CI green.
- `HookFailed` checked on chain: 3 asset-manager logs under `(address,string)`, none under `(address,bytes)`, data
  decodes to reason "External call failed", nothing indexed. Contracts repo not readable (404). Filed
  gosodax/sodax-sdks#753 (type Bug, gosodax board #1).

