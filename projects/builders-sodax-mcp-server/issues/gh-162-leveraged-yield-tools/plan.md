---
type: plan
repo: builders-sodax-mcp-server
github: 162
updated: 2026-12-02
related_issues: [159, 147, 79]
tags: [leverage-yield, mcp, swap, bridge, architecture]
---

# Plan: leveraged yield tools for the SODAX MCP

Read for this: `gosodax/sodax-mcp` PR 161 (`86b0a37`), sodax-backend `origin/development` (`da695bd9`), sodax-sdks
`origin/main`, live `api.sodax.com` on 2026-12-02. **[verified]** = read in code, run, or read live.
**[derived]** = follows from what was read, not run.

## The design in five lines

1. A vault deposit or withdraw **is an intent**, as a swap is: same backend queue, same statuses, an `operation`
   tag. The intent lifecycle (types, lifecycle routes, state, track, cancel, verify) moves from `swap/` to
   `shared/intent/` in one move-only commit, as PR 161 did for the code the bridge shares.
2. Track and cancel take a small `flow` object (which records, which routes, how a cancel is built). Swap passes
   its own; leverage passes another. Nothing is copied.
3. `services/leverage/` holds only what is new: the vault API client, the vault reads, and the prepare.
4. A withdraw and a leverage cancel are the same transaction with another payload (a message from the signer to
   their hub wallet). One new adapter method builds it for every chain family.
5. No `if (withdraw)` outside `leverage/prepare.ts`: what differs is data on the record.

## Scope

In: vaults and a wallet's holdings with USD values; deposit; withdraw; track; cancel. Sources: every chain the swap
tools start from (EVM spokes, Sonic, Solana, Sui, Stellar, NEAR, Injective).

Out: leverage positions (no HTTP API; the user: not needed yet), MPC-relay chains (the user: not needed; the SDK
refuses them and this server's pinned `@sodax/types` 2.3.0-rc.4 doesn't know them), Bitcoin (the SDK refuses it),
a partner fee on a withdraw (the backend route takes none).

## Facts

- **[verified]** Backend `LeverageYieldService` delegates deadline, submit-tx, status, packet, relay and cancel to
  `SwapsService`. Row statuses: `pending → relaying → relayed → posting_execution → posted_execution → solved |
  failed`. Scopes: `swaps:read` / `swaps:write`. submit-tx's identity includes `operation`.
- **[verified]** Deposit: an ordinary spoke `deposit` (Sonic: `createIntent`) to the swap's own spender. The shares
  go to the user's hub wallet: `dstChainKey = hub`, `dstAddress = hubWallet(srcChain, srcAddress)`.
- **[verified]** Withdraw: the wallet signs a message, no token moves, no approval. Spoke:
  `connection.sendMessage(hub, hubWallet, payload)`. Sonic: `walletRouter.route(calls)`. The intent says
  `srcChain = hub`, `srcAddress = hubWallet`.
- **[verified, run]** `reconstructCreateIntentData(intent, intentsContract, false)` equals a withdraw's payload byte
  for byte, with and without a fee (`@sodax/sdk` 2.3.0-rc.4, the installed one).
- **[verified]** Shares can only be withdrawn from the chain and address they were deposited from (the hub wallet is
  derived from both).
- **[verified]** Backend `/intents/cancel` can't build a spoke-signed withdraw's cancel (SDK `createCancelIntent`
  requires `relayId(srcChainKey) === intent.srcChain`).
- **[verified]** A non-EVM swap cancel is already an SDK-built `sendMessage`, checked by `callsPinned("cancel")`,
  which doesn't look at the payload. SDK `spoke.sendMessage({ raw: true })` dispatches to every family, Sonic
  included.
- **[verified]** `intent-canceller` cancels every orderbook intent past a non-zero deadline, whatever its creator or
  operation. **[derived]** The refund goes to the intent's `srcAddress` on `srcChain` (contract rule from
  `sodax-document/developers/technical-overview/intents.md`; the contracts repo isn't readable from this account).
- **[verified, live]** Four vaults; effective net APR can be negative (lsodaWEETH −0.83%); lsodaWEETH held 1.35
  weETH in all, so large quotes will be refused. The solver oracle prices all four shares and their assets, so
  `usdValue` and the swap's off-market check work as they stand. The four shares are in `GET /swaps/tokens`.

## Tools (toolset `leverage`: `SWAP_SCOPES`, `SODAX_LEVERAGE_TOOLS_ENABLED`, off by default)

| Tool | Does |
| --- | --- |
| `sodax_leverage_vaults` | Vaults: asset, effective net APR and its parts, leverage multiple, TVL (asset, USD). |
| `sodax_leverage_position` | `address`, `chain?`: what that wallet holds in each vault (shares, asset, USD). Without a chain: every source chain of the address's family. |
| `sodax_leverage_quote` | `action: deposit \| withdraw`: what the user would receive. A withdraw's `amount` in `unit: shares \| asset \| usd`, or `"max"`. Holds nothing. |
| `sodax_leverage_deposit_prepare` | `vault, fromChain, fromToken, amount, fromAddress` → approve if needed, the deposit, `quoteId`. |
| `sodax_leverage_withdraw_prepare` | `vault, fromChain, fromAddress, amount \| "max", toChain, toToken, toAddress` → one message, `quoteId`. |
| `sodax_leverage_submit_and_track` | `txHash, quoteId` → the six shared states. |
| `sodax_leverage_cancel` | `txHash, quoteId, cancelTxHash?` → the swap's two-call cancel. |

The token lookup and balance tools serve it through the swap catalog.

## Code

```
src/services/
  shared/intent/               moved from swap/, move-only, then the changes in the table below
    types.ts                   Intent, IntentRequest, BuiltIntent, the status row (from swapsApi.ts)
    api.ts                     deadline, submitTx, status, packet, relay, each taking a base URL
    records.ts                 IntentRecord (today's SwapRecord) + `operation?: "deposit" | "withdraw"`
    state.ts                   today's swap/status.ts
    track.ts, cancel.ts        today's, taking a `flow`
    verify.ts                  findIntentMismatch, taking the expected source side
    flow.ts                    interface IntentFlow { product(record), records, base, cancelStep }
  swap/                        what only a swap has
    swapsApi.ts                quote, tokens, allowance, approve, the cancel build
    catalog.ts, quote.ts       as today
    flow.ts                    SWAP: its records, its base URL, the backend's cancel build
  leverage/                    new
    leverageApi.ts             vault reads, quote/{deposit,withdraw}, intents/{deposit,withdraw}, allowance, approve
    vaults.ts                  registry, cached; resolve by name or address; RAY, WAD, bps into plain numbers; USD
    prepare.ts                 one skeleton (quote, minimum, deadline, market check, build, verify, steps, record)
                               and the two plans it runs: deposit, withdraw
    flow.ts                    LEVERAGE: its records, its base URL, a cancel built here
  shared/sources/              adapter.message(source, { kind, sender, hubWallet, payload }) → Step
    evm.ts                     the SDK's build, required to be: from the sender, no value, to the pinned connection
                               (Sonic: the wallet router)
    nonEvm.ts                  the SDK's build through today's callsPinned and finish
  sodax.ts                     buildMessage(srcChainKey, sender, hubWallet, payload): spoke.sendMessage, raw
src/tools/
  leverage.ts                  registers the tools; track and cancel call shared/intent with the leverage flow
  decisions/leverage.ts        vaults, quote, prepare; track and cancel through decisions/track.ts's PRODUCTS table
```

Imports: swap → shared, leverage → shared, bridge → shared. The boundary test becomes one rule: no product
imports another, and shared imports no product. That also ends PR 161's one deviation (shared code importing the
swap module's types).

### What changes for swaps, after the move (all of it)

| Change | Why it is safe for swaps |
| --- | --- |
| `track.ts`, `cancel.ts`: module-level `swapRecords`, `"swap"`, `buildCancel` become `flow.*`; the swap passes `SWAP` | Same values; the swap tests pass with import edits only. |
| Relay chain id: `intentChainId(record.srcChainKey)` instead of `record.intent.srcChain` (two call sites) | Equal for every swap. |
| Lifecycle calls take a base URL | Default is today's. |
| `findIntentMismatch` takes the expected source side as an argument | The swap passes what it computes today. |
| `operation` on the record, passed to submit-tx when set | Unset for swaps: the body is today's. |

The swap's cancel keeps the backend's build. Only leverage builds its cancel here.

### Prepare

Both plans run the same skeleton; a plan is data plus two calls.

| | Deposit | Withdraw |
| --- | --- | --- |
| Sends | `fromToken` on `fromChain` | shares of the vault, held by `hubWallet(fromChain, fromAddress)` |
| Receives | shares, to the hub wallet | `toToken` on `toChain`, to `toAddress` |
| Reads first | — | the share balance (`"max"` uses it; none there is refused, naming the chain-and-address rule) |
| Expected intent source | `fromChain`, the signer, the token's hub asset | hub, the hub wallet, the vault |
| Steps | `adapter.prepareSwap` as it is (approvals included) | `adapter.message` with the built payload; on EVM the backend's transaction must equal it byte for byte |
| Recipient check | none (the hub wallet) | `checkRecipient`, as a swap |

Shared by both: `findIntentMismatch` (amounts, minimum, deadline, recipient, fee envelope, creator = the user's hub
wallet, relay payload = the SDK's rebuild); the fee read from the built intent and shown; the off-market check; the
deadline and the record kept past it with the swap's own constants.

### The record

A `SwapRecord` plus `operation` and `vault`, in its own store (`Records("leverage")`), so a leverage `quoteId` is
simply not found by the swap tools and the other way round. `srcChainKey` and `srcAddress` are the signer's; the
relay id, the status key and the cancel's sender all come from them.

### Guards (reviewed 2026-12-02)

A withdraw moves no token: the wallet signs a message that makes the user's hub wallet run calls, and that wallet
holds everything the user has on the hub. So the payload is the thing to guard, and it is, twice: the intent is
checked field by field, then the payload must equal the SDK's rebuild from that intent (approve to the packaged
intents contract + `createIntent`), and the transaction signed carries exactly that payload to the hub wallet this
server derived.

Gaps the first draft left, now part of the work:

1. **Whose transaction a withdraw's hash is.** Nothing new is needed: on a spoke every message to the hub is the
   connection's `Message` log, and a withdraw's carries its payload as a swap's does; on Sonic the intent is created
   in the same transaction. `checkSent` only has to take the new product names (verified in `shared/sentTx.ts`).
2. **The vault must be one the registry lists**, on both paths, before any quote; and a withdraw's `inputToken` and
   a deposit's `outputToken` must be that vault's address. The registry is pinned from the packaged config
   (`leverageYieldVaults` in `@sodax/types`), not read from the backend. An earlier draft said the SDK has none:
   wrong, corrected 2026-12-02 when coding.
3. **A withdraw's amount** above the hub wallet's share balance is refused at prepare, not left to fail on the hub.
4. **Which sources are switched on** is one table (family → deposit, withdraw, withdraw's cancel), read by prepare
   and cancel, so a stage is a data change and a source not yet proven is refused before any call.
5. **No oracle price** for a side stays a warning, as for a swap. For a withdraw it is the only value check there
   is, so the result says in words that the amount received couldn't be compared with the market.

Known limits, the swap's own: a non-EVM hash is checked only by the backend; NEAR, Stellar and Injective builds are
the SDK's with no program pin; the quote is the backend's word (the vault list is pinned, guard 2).

## What is hard for an agent here, and what the tools do about it

| Difficulty | Handled by |
| --- | --- |
| Shares don't show in the wallet: they sit in the user's hub wallet, so a balance read says 0 after a deposit that worked. | A delivered deposit's result carries the position itself (shares now held, their value in the asset and USD), read once on delivery, and says they are in the SODAX account. `sodax_leverage_position` shows them any time. |
| A withdraw must be signed from the chain and address that deposited, and an agent doesn't remember which. | `sodax_leverage_position` takes an `address`; `chain` is optional. Without it, every source chain of that address's family is read in one hub multicall and the rows that hold shares come back, each with its chain. A withdraw prepared for a chain with no shares answers `NO_SHARES` with that call as its next action. |
| A withdraw looks wrong in a wallet: a contract call of no value, no token shown. | The step carries one sentence for the user (what is sold, the least received, to which address, and that nothing leaves the wallet), and the next step tells the agent to say it before the wallet opens. |
| The net APR can be negative. | The vault row gives the signed number and its parts. The quote's own "do you want to go ahead?" says the number when it is negative. |
| The vaults are small: a large amount finds no route (the solver's code -4; verified live with 50,000 USDC into lsodaWEETH). | That refusal is `AMOUNT_TOO_LARGE`, with the vault's TVL in USD, not retryable, and asks the user for a smaller amount. |
| The deadline and two signatures on a deposit. | The swap's own handling: the prepare gives `expiresAt`; a deposit sent late is submitted anyway, which starts its refund; an expired quote's next action is a new quote. Covered by an eval scenario. |
| Units: a withdraw is counted in shares, and a user says "100 dollars" or "half". | `sodax_leverage_quote` for a withdraw takes `amount` with `unit: shares \| asset \| usd`, or `"max"`, and answers the shares to pass on. The prepare takes shares or `"max"` only. One conversion, in one place. |
| No earnings history. | Not solvable here: nothing serves it. The position result says it shows the value now, not what was earned. |
| The record expires, and a cancel can't find its id. | By then the deadline has passed, and an unfilled intent past its deadline is cancelled and refunded without anyone asking. "Not found" for a leverage id says that and points at the position. |

## Learned from PR 161's last three commits (`9baacd5`, `12a945d`, `156f833`)

- **Never say a minimum as what arrived.** The status carries no delivered amount. A delivered deposit says the
  position read on delivery; the intent's minimum is named a minimum.
- **Every quote already ends in "do you want to go ahead?"** (`readyQuestion`). A negative net APR is a sentence in
  that question, not a second kind of answer: no extra branch for it.
- **Reuse the shared sentences:** `approveText` for a deposit's approve, `sendsToOwnAddressElsewhere` for a withdraw
  to the user's own address on another chain, "an approve already mined still counts" when a deposit is prepared
  again after it expired.
- **The partner fee tip** (`withFeeTip`) goes on a deposit quote, since a deposit takes the fee; not on a withdraw,
  which takes none. `PARTNER_FEE_HINT` names swaps and bridges: one more product list to extend.
- **Another's transaction asks for both the hash and the id** (`shared/follow.ts`): inherited, and it matters more
  here, where a deposit and a withdraw can be open together.
- **Something seen first by this process is a memo, not a record fact** (`hubRanSince`): the pattern for anything
  leverage only needs to wait on.
- **Run it with an agent that knows nothing of the tools before review.** `156f833` is five wording fixes from one
  such run; the scripted evals didn't find them. Part of step 6.

## States: the swap's, unchanged

| Backend | Deposit | Withdraw |
| --- | --- | --- |
| no row, tx not mined | `pending / not_mined` | same |
| just submitted, or `pending` | `pending / submitted`, `queued` | same |
| `relaying` … `posted_execution` | `in_progress / <stage>` | same |
| `solved` | `delivered / confirmed` (the hub is the destination) | `final_hop`, then `confirmed` by the packet; at once to Sonic; never to Injective |
| `intentCancelled` | `failed / returned` | same |
| `relayedForRefundAt` | `failed / returning` | same |
| `failed`, intent open on the hub | `failed / cancel_to_recover` | same |
| a cancel sent | `in_progress / cancelling` → `failed / returned` or `needs_support / cancel_unconfirmed` | same |
| `failed` before the hub, `abandonedAt` | `needs_support` | same |
| submit-tx refuses past the deadline | relay once → `failed / returning` | same |
| submit-tx refuses otherwise, or a 409 | `needs_support` | same |

Only the sentences differ, from one table in `decisions/track.ts`: a delivered deposit's shares are in the user's
SODAX hub wallet (`sodax_leverage_position` shows them, a wallet balance doesn't); a withdraw's
refund is shares back in the hub wallet, since nothing left the wallet.

## Review of this plan: what was cut, and why

| Earlier idea | Verdict |
| --- | --- |
| Move track, state, cancel to `shared/intent/` | **Kept**, with PR 161 taken as merged (user, 2026-12-02): a move-only commit on `development` is cheap, and the alternative had leverage importing swap and `swap/track.ts` serving what isn't a swap. |
| Factories (`followedIntent`, `cancelIntent`) | **Cut.** The moved functions take a `flow` argument instead. |
| `canCancel` on the state function | **Cut** with the cancel in scope: the states are the swap's. |
| Pricing shares through `previewRedeem` | **Cut.** The oracle prices the shares. |
| `messageStep` with two modes (check the backend's, or build) | **Cut.** Always built here; the caller compares where there is something to compare. |
| Holdings as an argument of the vaults tool (six tools) | **Rejected** (user, 2026-12-02): it is a branch inside one tool, half cached and half per wallet. `sodax_leverage_position` is its own tool: seven. |
| `LEVERAGE_REJECTED`, `LEVERAGE_MISMATCH` | **Cut.** The swap service is what refuses; `SWAP_REJECTED` and `SWAP_MISMATCH` say so. New codes only for new meanings: `UNKNOWN_VAULT`, `NO_SHARES`. |
| Deposit through `quoteSwap` with injected calls | **Rejected.** It would pull the price mode and the recipient defaults into a flow that has neither. The checks are shared; the orchestration isn't. |

## What will need care to maintain

1. **Every place that lists products.** `Product`, `Records`, `ACTION_TOOL_NAMES`, `PRODUCTS` in
   `decisions/track.ts`, `productOf` in `decisions/errors.ts`, `ActionModule`, `isActionGroup` in analytics,
   `alerts.ts`, `TOOLSETS`, `COMPOSITION`, `registrarsFor` (the token tools' purpose). A list that silently defaults
   to "swap" is the bug to look for (the workspace rule on changed shapes).
2. **Two cancel builds in one server:** the swap's from the backend, leverage's from the SDK. Say why in the PR.
3. **Step kinds:** `prepareSwap` names its last step `swap`; the leverage result renames it `deposit`, and the batch's
   `replaces` with it. One map in `prepare.ts`.
4. **SDK versions:** the backend builds with 2.4.0-rc.5, this server rebuilds with 2.3.0-rc.4. The swap lives with
   the same gap; a mismatch shows as `SWAP_MISMATCH` at prepare, never after a send.
5. **`flow` must stay four fields.** If it grows a callback per difference, the design has failed: stop and rethink.

## Work order

Step by step, with files and done-when: `plan-steps.md`.

## Not proven until it runs on canary

- The deposit rebuild equals the backend's build.
- A withdraw's cancel: the hub wallet cancels as the creator and gets the shares back **[derived]**.
- A withdraw message from each non-EVM family is built by the SDK and taken by the backend **[derived]**.

## Findings outside the scope

- The swap tools can already buy `lsoda*` to any Sonic address; such shares aren't in the hub wallet. With this
  toolset on, the swap quote should say so when a side is a vault share. Raise in the PR thread.
- `docs/developers/http-api/leverage.mdx` (sdks) says withdraws pay the backend's configured fee; the backend DTO
  says the instance has none.

## Process

No issue in `gosodax/sodax-mcp` yet: create it before coding. Hub PR when ready: repo card (toolset, env flag) and
an `IF-nn` row for the MCP as a consumer of `/v1/leverage-yield/*`.
