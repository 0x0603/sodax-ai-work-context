---
type: plan
repo: builders-sodax-mcp-server
github: 162
updated: 2026-12-02
related_issues: [159, 147]
tags: [leverage-yield, mcp, implementation-steps]
---

# GH-162 · steps to code

The design and its reasons are in `plan.md`. This file is what to do, in order. Symbols and line counts are as read at
`156f833` (`feat/159-track-from-backend-status`); check them again before each step.

## Before the first step

- Worktree: `git worktree add ../builders-sodax-mcp-server-wt-162 -b feat/162-leverage-yield-tools origin/feat/159-track-from-backend-status`
  from `repos/client/builders-sodax-mcp-server`. Then `pnpm i`.
- Baseline, written down with the commit: `pnpm lint`, `pnpm checkTs`, `pnpm test`, `pnpm build`.
- Rules that hold for every step:
  - One step is one commit. A step ends with the four gates green.
  - No commit or push without the user's word. No Claude attribution, no issue number in a commit subject.
  - Update a branch by merging, never rebasing. When PR 161 merges, merge `development` in.
  - A move-only commit changes import paths and nothing else. If a line must change, it belongs to the next step.
  - Stop and report instead of growing the design: see "Stop signs" at the end.

## Step 0 · move the intent lifecycle to `services/shared/intent/` (move-only)

| From `src/services/swap/` | To `src/services/shared/intent/` | Notes |
| --- | --- | --- |
| `status.ts` (+ test) | `state.ts` | As it is. |
| `track.ts` (+ test) | `track.ts` | As it is. |
| `cancel.ts` (+ test) | `cancel.ts` | As it is. |
| `records.ts` (+ test) | `records.ts` | As it is; `swapRecords` stays its name in this step. |
| `swapsApi.ts`: `BuiltIntent`, `Intent`, `SubmitTxStatus`, `IntentRequest`, their schemas | `types.ts` | |
| `swapsApi.ts`: `getDeadline`, `leavesTimeToSend`, `getSubmitTxStatus`, `submitTx`, `getSolvedPacket`, `relaySpokeTx`, and the private `call` / error mapping they share | `api.ts` | `call` is used by the routes that stay too: export it from `api.ts`, import it in `swapsApi.ts`. |
| `quote.ts`: `findIntentMismatch` and what only it uses (+ its tests) | `verify.ts` | |

Stays in `swap/`: `swapsApi.ts` (`getQuote`, `buildIntent`, `checkAllowance`, `buildApprove`, `getSwapTokens`,
`buildCancel`), `catalog.ts`, `quote.ts`.

`importBoundary.test.ts` becomes two rules, replacing the three there:
1. No product module (`swap`, `bridge`) imports another.
2. Shared code imports no product module, types included.

Rule 2 will fail on what shared code still takes from `swap/` (the dossier of #159 names `shared/sources/evm.ts` and
type imports). Each such import is either of something that moved in this step (fix the path) or of a swap-only thing:
that one is passed in by the caller, as `buildCancel` already is.

**Done when:** the gates are green; `git diff --stat -M` shows renames and import edits only; no test body changed.

## Step 1 · one `flow` instead of module-level swap values

New `shared/intent/flow.ts`:

```ts
export interface IntentFlow<T extends IntentRecord = IntentRecord> {
  /** The word every shared sentence and error uses for this record. */
  product(record: T): Product;
  records: Records<T>;
  /** The API prefix its lifecycle routes sit under: /deadline, /submit-tx, /submit-tx/status, /intents/packet, /intents/submit. */
  base: string;
  /** The cancel a wallet signs, checked before it is handed out. */
  cancelStep(source: Source, record: T): Promise<CancelStep>;
}
```

Changes, each with why a swap behaves as before:

| File | Change | Swap |
| --- | --- | --- |
| `records.ts` | `SwapRecord` → `IntentRecord`, plus `operation?: "deposit" \| "withdraw"` and `vault?: string`. `swapRecords`, `swapRecord` leave for `swap/flow.ts`; `intentRecord(flow, quoteId)` replaces `swapRecord`. | Fields unset. |
| `api.ts` | Every function takes `base` as its first argument. `submitTx` sends `operation` when given. | `SODAX_SWAPS_BASE_URL`, no `operation`. |
| `track.ts` | `const SWAP: Followed` → `followed(flow): Followed<IntentRecord, SubmitTxStatus>`, the same object with `flow.*` in place of the swap's values. `trackSwap` → `trackIntent(flow, input)`. | Same values. |
| `track.ts`, `cancel.ts` | `relaySpokeTx(record.intent.srcChain, …)` → `intentChainId(record.srcChainKey)` (two call sites). | Equal for every swap. |
| `cancel.ts` | `cancelSwap` → `cancelIntent(flow, input)`. `source.adapter.cancelStep(source, found.intent, buildCancel)` → `flow.cancelStep(source, found)`. `afterSend(error, "swap")` → the flow's product. | Same. |
| `verify.ts` | `findIntentMismatch` takes `expected: { srcChain, srcAddress, inputToken }` instead of working it out from the request. | The caller passes what was computed inside. |
| `shared/errors.ts` | `Product` gains `"deposit" \| "withdrawal"`. **As built:** one `"leverage"` product, with `NOUN` (what sentences call it) and `SERVICE` (the API that runs it); deposit/withdraw is `record.operation`. | — |
| `shared/sentTx.ts` | `kind: Product \| "cancel"`. On the hub: a bridge is `Message`, a cancel is `IntentCancelled`, anything else `IntentCreated`. On a spoke nothing changes (the connection's `Message` carrying the mark). | Same branch as today. |
| `swap/flow.ts` (new) | `SWAP: IntentFlow` = `{ product: () => "swap", records: swapRecords, base: SODAX_SWAPS_BASE_URL, cancelStep: (source, record) => source.adapter.cancelStep(source, record.intent, buildCancel) }`. | |
| `tools/swap.ts` | Calls `trackIntent(SWAP, …)`, `cancelIntent(SWAP, …)`. | |

After `Product` grows, the compiler lists most places that enumerate products. Find the ones it can't with
`rg -n '"swap"|"bridge"' src --glob '!*.test.ts'` and decide each: `PRODUCTS` (`decisions/track.ts`), `productOf`
(`decisions/errors.ts`), `ActionModule` (`actionTool.ts`), `isActionGroup` (`analytics.ts`), `alerts.ts`, the
`FULL` texts in `recordStore.ts`, `wrongTx` in `follow.ts` (`bridgeId` or `quoteId`), `PARTNER_FEE_HINT`.

**Done when:** the swap and shared tests pass with only call-site edits (`trackSwap(x)` → `trackIntent(SWAP, x)`);
no expected value in a swap test changed.

## Step 2 · `adapter.message`

`SourceAdapter` (`shared/sources/types.ts`) gains:

```ts
/** A message from the signer to their own hub wallet, which runs `payload` there: a withdraw, or a cancel built here. */
message(source: Source, message: { kind: "withdraw" | "cancel"; sender: string; hubWallet: string; payload: string }): Promise<Step>;
```

- `sodax.ts`: `buildMessage(srcChainKey, sender, hubWallet, payload)` = `sodax.spoke.sendMessage({ raw: true, … })`
  with `dstChainKey` the hub. `buildNonEvmCancel` shows the shape; it can't be reused, because it goes through
  `createCancelIntent`, which refuses an intent whose `srcChain` isn't the signing chain.
- `evm.ts`: the SDK's build must be: `from` the sender, no value, `to` the pinned connection with calldata that
  `decodeSendMessage` reads as `(HUB_RELAY_ID, hubWallet, payload)`; on Sonic, `to` the wallet router, with the calls
  the existing hub cancel check reads. Anything else is `SWAP_MISMATCH`.
- `nonEvm.ts`: `stepOf(family, source, "cancel", finish(raw))`: `callsPinned("cancel")` is the check of a message to
  the hub and doesn't read the payload. `NonEvmStep.kind` and `EvmStep.kind` gain `"withdraw"`; the pin check keys on
  "is a message", not on the step's name.

Tests per family: the step for a given payload; a build to another program or connection is refused.

**Done when:** the gates are green and nothing calls `message` yet.

## Step 3 · vault reads and the toolset

- `services/leverage/leverageApi.ts`: `GET vaults`, `vaults/:name`, `apr/effective`, `total-assets`,
  `preview/withdraw`, `preview/redeem`; schemas with zod, as `swapsApi.ts` does. Base
  `${SODAX_API_ORIGIN}/v1/leverage-yield` in `constants.ts`.
- `services/leverage/vaults.ts`: the registry, cached; `resolveVault(nameOrAddress)` → `UNKNOWN_VAULT`; RAY, WAD and
  bps turned into plain numbers once; USD through `usdValue(vault, shares)` (the solver oracle prices the shares).
- `services/leverage/position.ts`: `positions(address, chain?)`. Without a chain: every source chain of the address's
  family that the source table (below) lists. Hub wallet per chain (`userHubWallet`), then one multicall of
  `balanceOf(vault, hubWallet)` on the hub. Rows with shares only, each with its chain.
- `services/leverage/sources.ts`: one table, family → `{ deposit, withdraw, cancelWithdraw }` booleans. Read by
  position, prepare and cancel. First values: EVM and Sonic `{ true, true, false }`, the rest all false.
- `toolsets.ts`: `leverage: { keyed: true, scopes: SWAP_SCOPES, envFlag: "SODAX_LEVERAGE_TOOLS_ENABLED", defaultOn: false }`.
  The compiler then asks for `COMPOSITION.leverage` in `server.ts`.
- `tools/leverage.ts`: `sodax_leverage_vaults`, `sodax_leverage_position`. `tools/decisions/leverage.ts` for their
  `nextAction`. `ACTION_TOOL_NAMES` gains all seven names now.
- `apiDriftCheck.ts`: the leverage routes used.

**Done when:** with the flag on, both tools answer against canary; with it off, neither is listed.

## Step 4 · deposit

`services/leverage/prepare.ts`, one skeleton run by two plans. The skeleton, in `quoteSwap`'s order
(`swap/quote.ts`, read it first): room in the store → resolve → source switched on → quote → minimum from slippage →
deadline → off-market check → build → `findIntentMismatch` → steps → record.

Deposit plan:

| | |
| --- | --- |
| Quote | `POST quote/deposit` `{ vault, tokenSrc, tokenSrcChainKey, amount, quoteType: "exact_input" }` |
| Build | `POST intents/deposit` |
| Recipient | `userHubWallet(fromChain, fromAddress)`; no recipient check |
| Expected source | the source chain, the signer, the token's hub asset |
| Steps | `adapter.prepareSwap` as it is, the last step's kind renamed `deposit` (and the batch's `replaces`) |
| Record | `operation: "deposit"`, `vault` |

- `services/leverage/flow.ts`: `LEVERAGE: IntentFlow` = `{ product: r => (r.operation === "withdraw" ? "withdrawal" : "deposit"), records: new Records("leverage"), base, cancelStep }`
  where `cancelStep` is `adapter.message` with `kind: "cancel"`, `payload: cancelPayload(record.intent)`,
  `sender: record.srcAddress`, `hubWallet: record.intent.creator`. It refuses first where the source table says no.
- Tools: `sodax_leverage_quote`, `sodax_leverage_deposit_prepare`, `sodax_leverage_submit_and_track`
  (`trackIntent(LEVERAGE, …)`), `sodax_leverage_cancel` (`cancelIntent(LEVERAGE, …)`).
- Decisions, with the shared sentences: `readyQuestion` (naming a negative net APR in it), `approveText`,
  `withFeeTip` on a deposit quote, "an approve already mined still counts". A delivered deposit reads the position
  once and says it; the intent's minimum is called a minimum. `PRODUCTS` gains `deposit` and `withdrawal` (as built:
  one `leverage` row in `decisions/products.ts`; the decisions word deposit/withdrawal from `operation`).
- No route for the amount (the solver's code -4) → `AMOUNT_TOO_LARGE` with the vault's TVL in USD, not retryable.
- Redis prefix `sodax-mcp:leverage:v1:` in `index.ts` (`openRecordStore`).

**Done when:** unit tests cover each row of the states table in `plan.md` for a deposit; one deposit and its track
run on canary from an EVM spoke and from Sonic, hashes in the PR.

## Step 5 · withdraw

Withdraw plan, the same skeleton:

| | |
| --- | --- |
| First | the hub wallet's share balance; none is `NO_SHARES` (next action: `sodax_leverage_position` with the address); more than held is refused |
| Quote | `POST quote/withdraw`; `amount` in `unit: shares \| asset \| usd` or `"max"`, turned into shares in `vaults.ts` |
| Build | `POST intents/withdraw` |
| Recipient | `toAddress`, through `checkRecipient` |
| Expected source | the hub, the hub wallet, the vault |
| Steps | `adapter.message` with `kind: "withdraw"` and the built payload; on EVM the API's own transaction must equal it byte for byte |
| Record | `operation: "withdraw"`, `vault`; the off-market check with no price is said in words in the result |

- The payload must equal `reconstructCreateIntentData(intent, intentsContract, false)`: equal in a run with the
  installed SDK, with and without a fee. Keep that run as a unit test.
- The step carries one sentence for the user: what is sold, the least received, where, and that nothing leaves the
  wallet. `sendsToOwnAddressElsewhere` for the recipient.
- Track needs nothing new: on a spoke the message's log carries the payload (the swap's mark); on Sonic the intent is
  created in the same transaction (the swap's hub mark).

**Done when:** unit tests cover each row of the states table for a withdraw; one withdraw and its track run on
canary from an EVM spoke and from Sonic.

## Step 6 · around it

- Contract test and e2e script on canary for the seven tools; the drift check lists every route used.
- README (toolset, flag, tools), `src/public/next-action.md`, `COMPOSITION.leverage.instructions`.
- Evals: a deposit; a wrong hash; an expired quote; "withdraw everything" with no chain named; shares that don't
  show in the wallet after a deposit.
- One run with an agent that was told nothing about the tools; fix the wording it trips on.
- `/simplify`, then `/code-review`; fix only what this diff caused. Then wait for the user's "commit push".
- Hub docs PR: the repo card (toolset, flag) and an `IF-nn` row for `/v1/leverage-yield/*`.

## Switching sources on (data changes in `leverage/sources.ts`, each its own small PR)

1. EVM and Sonic: deposit, withdraw, a deposit's cancel. Ships with the feature.
2. A withdraw's cancel, after one run on canary shows the shares back in the hub wallet.
3. Solana, Sui, Stellar, NEAR, Injective, each after one deposit and one withdraw there on canary.

## Stop signs: report to the user instead of going on

- `IntentFlow` needs a fifth field, or a callback per difference.
- A swap test's expected value has to change in step 0 or 1.
- `leverage/prepare.ts` repeats most of `quoteSwap`: lift what is common into `shared/intent/` first, as its own
  commit.
- The deposit rebuild doesn't equal the API's build on canary (the API builds with a newer SDK).
- A canary run contradicts a **[derived]** claim in `plan.md`.
