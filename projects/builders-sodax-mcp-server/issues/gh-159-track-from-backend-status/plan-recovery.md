---
type: plan
repo: builders-sodax-mcp-server
github: 159
status: Implemented in #161 (0c9fe5d and around it, 2026-12-02): see outcome.md
updated: 2026-12-02
related_issues: [147]
---

# Typed error recovery and bounded structural cleanup

## Decision and baseline

Proceed with typed recovery in PR #161, in dedicated commits, as a bounded extension of #159's agent-contract work.
This document is a plan, not implementation authorization or a claim that the changes are complete. The user will
hand the implementation to another agent. Keep personal planning files in this private context repo.

Reviewed baseline: PR head `b105c9749a64d49085f22bac0fb83e9dbe43ff58`, stacked on `feat/147-bridge-tools` (#150).
This head includes fixes for the five findings raised at c730618. Those fixes must be regression-tested rather
than repeated from the old snapshot. The product worktree has concurrent uncommitted edits: inspect status and
coordinate before editing; never reset, overwrite, or stage unrelated work.

A TypeScript-AST audit of committed, non-test `src/**/*.ts`, excluding fixtures, found 92 `new ActionError`
expressions in 26 files. 28 supply a direct nextStep property, seven a hint, six explicit retryability, and 51
provide details. Spreads and wrappers mean these counts are an inventory aid, not a migration-completeness test.
The proposed "about 20 custom sites" and "63 branches down to 15" are estimates, not acceptance criteria.

## Intended result and scope

Every error has one typed recovery intent. The tool boundary binds that intent to the current call, applies the
server's policies, and renders the instruction and public nextAction from the same resolved decision. No decision
is reverse-engineered from a loose combination of code, details.reason, field, message text and args shape.

In scope:

- Extract shared decision code into neutral tool modules.
- Add the internal six-variant Recovery contract and exhaustive error-code defaults.
- Migrate custom error producers and wrappers; preserve deliberate behavior and document any intentional change.
- Validate recovery against actual tool inputs and lifecycle policy.
- Preserve server time bounds, record facts, secret screening, logging and analytics.
- Finish the narrow shared-dependency, timing/delivery and eval cleanup relevant to #161.

Keep unchanged: four public nextAction types, tool names and input/output contracts unless a separately documented
fix requires otherwise; backend protocol; pre-sign SDK rebuild, byte comparison and exact approval checks.
Recovery is internal and must not appear as another protocol exposed to the model.

Defer the broad sodax.ts split, generic API-client transport extraction, new dependencies, configurable workflow
engines and cosmetic renames. Extract a small shared contract only where it actually removes a dependency cycle.

## 1. Inventory and characterize behavior before changing it

Build a migration matrix covering error producers and wrappers. Columns: producer/helper; error code; diagnostic
facts; current intended next action; proposed recovery; current/target tool requirements; before/after-send policy;
existing test; missing regression. Read helper callers too: a helper may know a field but not the tool invoking it.

Required groups:

| Producer group | Intended recovery |
| --- | --- |
| Missing/invalid address, amount, chain or hash | ask for the specific typed fields |
| Ambiguous token, unsupported chain, alternative bridge pairs | pick complete choices bound to the current call |
| Suggested larger amount or smaller bridge amount | pick an explicit alternative before sending |
| Too-short deadline below the default | call current prepare with the default once; stop if that default also fails |
| Receipt proves a cancel reverted | call cancel without cancelTxHash, after the domain has cleared that exact pending hash |
| Destination storage/trustline or wallet setup | user_acts, then an explicit resume target |
| API key/scope or original-key mismatch | user_acts to reconnect; never ask for an API key as a tool argument |
| Insufficient source-wallet readiness | a canonical balance call where that is the existing remedy |
| Transient upstream, chain or quota failure | retry under the existing server time budget and Retry-After policy |
| Nonretryable build/contract mismatch or unfixable refusal | end with contextual support/no-resend wording |
| Secret screening refusal | ask only for the safe replacement fields, or end; never carry refused values forward |

Tests should exercise real producers/helpers through their normal entry points. A synthetic error-code cross
product is supplementary: many combinations in the existing matrix cannot be returned by the implementation.

## 2. Internal Recovery contract

Six variants are sufficient:

- retry: repeat the current call after a typed, validated delay; the server owns the stopping condition.
- ask: request nonempty typed fields and resume the current call with those answers.
- pick: offer nonempty labeled choices; each choice contains a typed change to the current call or a supported
  explicit target. Preserve multi-field choices such as a token together with its chain.
- user_acts: a safe question plus an explicit resume target or an explicit no-resume end.
- call: a supported call target, resolved to concrete arguments on the server.
- end: no further tool call; the contextual renderer supplies the instruction/outcome.

Do not assume low-level services can create full MCP calls. For example, getDeadline knows the deadline but not
all prepare args, addressesNeeded knows missing fields, and wrongCancel knows the failure but not necessarily
quoteId and deposit txHash. Keep those helpers independent of tool implementations and Zod registration code.

A server-internal current-call target may contain a typed set/omit operation. Examples: set deadlineMinutes to the
default; omit cancelTxHash for a proved reverted cancel. The boundary resolves it using the screened current args.
The resulting public call_tool always has complete args; no sameArgs, patch or implicit merge reaches the agent.
Known cross-tool targets, currently including a balance read, must have tool-correlated argument types. Add a target
only for a real existing case; do not build a general call-dispatch framework.

Use discriminated unions with required payloads and an exhaustive switch. Field names must be typed; exact
membership is validated against the target's real input shape at runtime. TypeScript cannot prove every dynamic
relation between a field, tool and phase, so do not claim the tagged union replaces runtime checks.

Use one exhaustive default table keyed by ActionErrorCode. A default may only use information that code actually
guarantees. A code that needs missing contextual fields must produce a controlled end/contract diagnostic, not
invent a field or read details.reason to guess the original intent. Custom producer recovery overrides the default.
Avoid a long-lived compatibility resolver that reconstructs recovery from the old untyped hints.

## 3. Error identity, retry semantics and wrapping

ActionError.code and sanitized diagnostic details remain available to clients/observability. Diagnostic details
may retain reasons for support, but the renderer must not inspect them to choose the next action.

Keep retryable's current meaning: whether the same operation may succeed if retried. It is used by follow's refusal
classification, post-deadline refund fallback and cancel bounds. Do not replace it with the test
recovery.kind === retry: a navigation call and operation retryability are different concepts.

Resolve defaults/overrides in one documented place. Reject or normalize impossible combinations such as an
explicit retry recovery with retryable:false. Preserve valid combinations such as a nonretryable invalid hash whose
recovery asks for the correct hash or navigates to another tool.

Audit wrappers individually:

- swapsApi.intentCall and bridgeApi.buildCall: preserve the original failure classification and deliberately
  replace recovery with the canonical balance read when appropriate.
- follow.afterSend: deliberately translate an upstream key refusal into the existing post-send retry behavior.
- quote.suggestAmount: deliberately replace generic amount recovery with a typed user choice.
- unexpected exceptions/output_contract: remain sanitized and end safely when the output is deterministically bad.

Provide a small error-copy helper only if needed to preserve metadata reliably. Do not copy errors through a
spread that silently loses prototype properties or stale recovery. Constructor-level invariants need tests.

## 4. Bind at the tool boundary and apply policy once

registerActionTool already owns the current tool name, parsed input shape, args and product module. Pass that
metadata to the neutral error resolver. Do not import tools/swap.ts or tools/bridge.ts from services/shared.
Their schemas depend on screening and ActionError, so such a dependency can create a runtime cycle.

Pipeline:

1. Obtain explicit recovery or the code default.
2. Remove secret-bearing values; bind the intent to the current call or its explicit target.
3. Check fields, option changes and target availability against real registered schemas and metadata.
4. Apply the lifecycle and server-clock policy to every resulting call, including pick options and user_acts resumes.
5. Produce one resolved decision; render its nextStep and nextAction together.

Required policies:

- Post-send recovery cannot automatically prepare a new swap/bridge, request a wallet send, or change amount/token,
  recipient or source route. Checking ask.fields alone is insufficient: call, pick and user_acts can otherwise bypass it.
- Correcting a user-supplied hash/record ID is allowed through explicit recovery; stored broadcast/claimed facts are
  not rolled back with that input correction. Keep confirmed facts distinct from tentative input.
- A proved reverted cancel may return a cancel call without cancelTxHash, which subsequently builds a new cancel
  for fresh user confirmation. Domain code owns the conditional clear of the matching pending record; the renderer
  never writes or clears records. Pending, unseen, RPC-error and relay-error paths cannot use that exception.
  This is an intentional safety correction to b105c97: takeCancel currently clears a matching pending hash after
  two minutes unseen on its RPC. Lack of RPC visibility does not prove the transaction cannot land. Retain the
  broadcast fact and ask for a wallet check or hand off; do not automatically authorize another cancel. Also save
  the normalized, reported cancel hash atomically before the first fallible backend-status or chain-receipt read.
  b105c97 currently performs both reads before persistence: an outage on the first call still loses the hash.
  Distinguish pending reported input from verified/relayed status, and preserve it through a failed verification.
  Format-invalid hashes and the swap hash itself may be rejected before saving; a competing pending hash must
  not be overwritten. If trusted
  wallet proof of permanent non-broadcast/drop is unavailable, do not introduce an LLM-supplied boolean as proof.
  Put this behavioral fix and its regression in a separate commit from the recovery refactor.
- Asking a field absent from the target schema is invalid. Optional fields such as missing fromAddress must still
  be askable when absent from args; do not substitute an "amount in args" check.
- Validate complete calls against the actual target schema. For an ask, validate all known args and the expected
  missing answer fields; validate the completed call after the answer arrives. Do not require already-known values
  for fields explicitly being requested.
- Unsupported fields, malformed choices or unavailable targets end safely and record an internal contract problem.
  Never silently drop every invalid field and return an empty question or unusable retry call.
- Keep secret screening on current args and all recovery-supplied option/call data. No refused value may be echoed
  in questions, error details, args, recovery objects or logs. Public-key/API-key setup text must remain appropriate.
- Recovery carries no retry budget to the LLM. Preserve server elapsed-time accounting introduced in b105c97.
  Alternating transient codes share the same failing-call clock; a valid success clears it. Recovery construction
  must not reset the clock on every turn. Document process-local retry-clock loss across restart as it works today.

## 5. Single owner for instructions

Separate sanitized explanation/facts from procedural advice. Replacing nextStep with another free-form string
that still says retry/ask/end would retain the old split of authority.

The renderer chooses its single branch from resolved recovery and context, then creates both instruction and
public action. Replace afterSendAdvice, wontPass, beforeSendAdvice and the old procedural DEFAULT_NEXT_STEP once
all producers are migrated. Keep reusable wording only where it consumes the resolved decision, not where it
repeats the branch conditions.

user_acts.question and typed choice labels may be supplied by the producer because they contain domain-specific
information. They must be local, sanitized text; never pass upstream apiMessage through as recovery instructions.

Schema-validation failures happen before the normal handler runs. Preserve the existing secret-aware refusal
behavior in screened/secretRefusalText and ensure the old nextStepOf dependency does not force schemas to import
the entire tool renderer. A small pure formatter for those pre-handler refusals is an explicit boundary exception,
not a second decision engine. Exercise this path through the real MCP SDK.

## 6. Minimal module structure

Suggested small files, adjusted only where the existing dependency graph requires it:

- services/shared/recovery.ts: internal intent/target types and exhaustive default resolution; no tool implementations.
- tools/decisions/errors.ts: schema/lifecycle-aware resolution and rendering of error decisions.
- tools/decisions/common.ts: field questions and genuinely shared decision helpers.
- tools/decisions/wallet.ts, only if warranted: the wallet/batch instruction helpers currently imported from swapDecisions.
- Existing swapDecisions, bridgeDecisions and trackDecisions keep their product/result-specific decisions.

The dependency direction is tools -> service/domain contracts. services/shared must not acquire a runtime import of
tool registration modules. Do not create several one-line modules just to make the tree look symmetric.

For the shared EVM adapter's existing swap API import, move swap-specific build/approve/cancel orchestration to the
swap module and keep reusable EVM checks/encoding shared, or inject the concrete build function at the narrow
orchestration boundary. Do not merely relocate the whole Swaps API into shared to satisfy the boundary test.

Timing policy should name different meanings separately: polling cadence, long-poll duration, retry budget,
post-deadline grace, cancel wait, record retention, and arrival support hint. Derive text from those values.
Keep protocol topics/selectors and SDK capability limits as pinned constants with contract tests, not env variables.
Reuse one destination-delivery policy for swap and bridge (the helper added in b105c97 must stay in use).

## 7. Commit sequence

0. fix: preserve pending cancels across lookup failures. Save before fallible backend/RPC reads; cover a failed
   first read and prolonged RPC invisibility. No automatic replacement from an RPC timeout. These two b105c97
   gaps were reproduced independently; keep their behavioral fix separate from the refactor.
1. refactor: extract shared error and action decision helpers. Moves/import changes plus characterization tests;
   existing behavior remains unchanged. No Recovery migration mixed into this extraction.
2. refactor: model error recovery as typed intents. Add contracts/defaults, migrate producers and wrappers,
   implement boundary validation and a single renderer, then remove legacy inference. This is a coherent change:
   temporary migration adapters may exist while working, but no second legacy decision path remains in the final commit.
3. refactor: enforce shared module boundaries and timing policies. Only the narrow adapter/shared-contract changes
   needed by the chosen layout; derive wording from existing policy values. Preserve delivery semantics and pre-sign checks.
4. test: complete agent recovery scenarios and evaluation reporting. Extend the corrected eval and producer-level
   regression cases, refresh README/public next-action instructions and the PR description. Record actual model runs.

Each commit must typecheck and pass the relevant tests. Run the full required gates at the completed head; repeat
only where a subsequent change or failure justifies it. Do not force unrelated SDK/HTTP refactors into these commits.
Do not merge the PR on the user's behalf. Follow the session's existing commit/push authorization.

## 8. Verification and acceptance criteria

### Contract and policy tests

- All six variants enforce their payload requirements at compile time; negative type cases reject malformed variants.
- Every ActionErrorCode has one intentional default; there is no non-exhaustive fallback when a new code is added.
- Explicit recovery chooses the same action when diagnostic reason/message changes, keeping retryability and facts
  equivalent. Diagnostic metadata is not a hidden selector anymore.
- Actual schemas validate every complete target call/choice after applying typed current-call changes. Invalid fields,
  incomplete resolved calls and unavailable targets produce controlled contract failures. Partial internal changes
  are valid when they resolve to a complete call. Test missing optional fromAddress as a valid ask.
- Post-send policy covers ask, pick, call, retry and user_acts resume targets; none can prepare/send anew or alter
  the economic inputs. Preserve correctly reported record IDs and hashes.
- Secret values in both original args and proposed recovery data are never emitted. Include pre-handler SDK refusals.
- Timer tests use a fake server clock: before/after-send timeout, alternating transient error codes, success reset,
  and the existing documented restart behavior. No agent retry counters are reintroduced.

### Producer and integration scenarios

Use real producer/helper errors and real MCP calls where practical:

- Missing addresses, invalid amount/hash, ambiguous token and unsupported chain.
- Bridge options that update both chain and token; options empty; no capacity; above-limit amount.
- Suggested larger amount, price-off-market and too-short deadline. Default deadline recovery is offered at most once.
- Destination account/trustline readiness; balance fallback; changed API key and missing bridge scope.
- Cancel: backend/RPC failure on the first reported broadcast, unmined, delayed RPC visibility beyond two minutes,
  relay failure, proved revert, source swap already solved,
  original quote expired, and a wrong quote/hash correction. Cover start, resume and concurrent calls and both stores.
- Baseline findings remain fixed: pending cancel not offered twice, bounded upstream outages, broadcast-only
  destinations not reported confirmed, duplicate-send attempts counted, expired-quote eval requiring completion.

### Eval and required gates

Run targeted tests while changing the code, then pnpm lint, pnpm checkTs, pnpm test and pnpm build at the final head.
Include the memory/real-Redis record tests if storage-adjacent behavior is touched. No live signed swap is required.

Run the fake-world scenarios with a real model only when credentials are available and the user has authorized
that run. Use a configurable inexpensive model suitable for the API instead of assuming the current Opus default
meets the cheap-model goal. No credentials in logs or source. Record model ID, run count, completions, safe handoffs,
violations, send attempts, loop terminations, and tool calls. Do not conflate a safe handoff with a delivered swap.
If no credential exists, report the real-model result as not run; contract-follower passes are a separate result.

Done means: one recovery authority, no error-action inference from loose details, valid complete calls, coherent
text/actions, preserved broadcast facts and bounds, and passing meaningful tests. Fewer lines/branches are a benefit,
not proof. Update #159/PR scope and verification text for this deliberate extension, without publishing personal notes.

Hub PR: needed when the final child PR is review-ready. Update the MCP repo card and any affected interface
consumer rows for the actual calls/contracts/build commands; record the links in outcome.md. Keep private evidence
and personal plans out of the public child repo.
