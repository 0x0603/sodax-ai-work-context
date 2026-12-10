---
type: brief
repo: builders-sodax-mcp-server
github: 162
status: Review — PR 163 (base: PR 161's branch), head `ce491a0` (2026-12-10): merge `cedbb48` of 161's `ab73a97` with the second-deposit guard ported, then `ce491a0` with 161's `921300e`; CI green
next: R0bi7's round 4 or approval; check hub #195 against `ce491a0`; retarget to development after #161 merges
related_issues: [159, 147, 79]
updated: 2026-12-10
---

# Leveraged yield tools · brief

## State in five lines

All seven tools are coded in the worktree `repos/client/builders-sodax-mcp-server-wt-162` on branch
`feat/162-leverage-yield-tools` (base `5b9b9a8`), first committed as `33cbeb5` (head now `cebb5a6`, see Review). Gates green then: lint, checkTs,
vitest 75 files / 7423 tests, build. A vault op is an intent, as a swap is: `shared/intent/` holds the lifecycle and,
since /simplify, the shared price, keep and intent check (`shared/intent/prepare.ts`) that both `swap/quote.ts` and
`leverage/prepare.ts` run on. Product facts (tools, service, noun) live in one table each.

## Agent test, 2026-12-02 (Docker, production API, verdict)

A headless agent ran 9 scenarios; real depositors (found from Sonic share transfers) covered position and a real
withdraw prepare. The oracle does price `lsoda*` shares, so the market check runs. Fixed after it: a dust withdraw
looped between AMOUNT_TOO_LOW and INVALID_AMOUNT (a suggestion now never exceeds the shares held); `leverage` was the
SDK's debt ÷ equity (now `exposure` = 1 + it); the yield and a large-part-of-vault caveat now show at ready too;
position refuses a chain no deposit starts from and leaves out rows under a cent; a withdraw reads shares before
asking for a recipient; leverage help line. Left: risk data (needs backend), percent amounts, the withdraw's
"amount to send, in token units" ask, and pre-existing swap behaviour (no balance check, txHash format on not_found).

## Review, 2026-12-03 to 2026-12-07

- R0bi7 (CHANGES_REQUESTED, 2026-12-03), three threads, none answered on GitHub yet, all fixed with tests: the
  zero-output path didn't cap the suggestion at the shares held (`7e2f866`, then `bd1c261`: both paths share one
  `suggest` with `held`); a vault with an unpackaged token stopped boot (`bd1c261`: skipped and logged,
  `vaults.test.ts`); `Promise.all` in the vaults tool (`bd1c261`: `allSettled`, the unread ones named in `unread`).
- 2026-12-07, the user's whole-source review, every item fixed (`bd1c261`): no suggestion above what is held (all of
  it unpriced is retried, worth less than the usual least ends); Bitcoin withdraw refused at the quote; a source no
  swap starts from refused in a vault's words (`leverageSource`, `checkWithdrawTo` in `families.ts`); a zero oracle
  price is no price; `unit` optional (deposit refuses any, withdraw asked in its unit); token tools name every
  toolset served; a failed withdraw says `refunding`; refund relay recorded once; the contract test's regex skipped
  most cases; a withdraw the API builds with its own partner fee is refused (backend `development` ee8a2cc1 sets
  none). Then merged #161's `905dd8d` (`cebb5a6`, 8 conflicts; `swap/track.ts` removed, #161's cancel changes moved
  into `shared/intent/cancel.ts`). Gates: lint, build, 9,095 tests with Redis. CI green.

## Review round 2, 2026-12-08

R0bi7-sodax-worker (pullrequestreview-6241517862, at `390232e`): F1 drift check / contract test / canary missing while
"Closes #162"; F2a no-USD-price never said; F2b a zero oracle price refused a quote; C1-C3 carries for switches still
off. Fixed in `wt-163`, NOT committed: F2b in `usdValue` (price <= 0 is no price, swaps too; every other caller already
did so); F2a a "No USD price now for ..." sentence for vaults, holdings and `held`; #161's F4 fix ported to
`shared/intent/`. F1: PR body now "Refs #162" (the hub's link form) and says #162 stays open for them, the flag off outside canary until they pass. Gates: lint, checkTs, build, 9,109 tests
with Redis.

Decision 2026-12-09 (R0bi7's Slack rule): code frozen at `a170b9f`. F2a/F2b fixed; F1 stays "Refs #162" with the flag off
outside canary (the good-enough call). The 17 should-fix + 3 nits wait (S1 checked: without the API's `tx` the user still
signs this server's own SDK build, `sources/evm.ts` `messageStep`). C2/C3 apply only once `cancelWithdraw` or a non-EVM
family is switched on: both are off. Posted 2026-12-09: C2 discussion_r4851539651, C3 discussion_r4851539810, should-fix
note issuecomment-7540158629.

## Review round 3, 2026-12-10

R0bi7's must-fix (merge #161's `583c752`/`ab73a97`, port `intentOnHub` + `held_on_hub` into `shared/intent/`): done
in merge `cedbb48`. The guard runs in track and before `flow.cancelStep`; `REJECTED` in `errors.ts` gives a
leverage batch `SWAP_REJECTED`. The auto-merge silently narrowed `isToolError` to swap/bridge (no conflict, no
failing test): back to `endsWith("_error")`, with a test per product. Every S1-S17 and nit has its own reason
(issuecomment-7575041716); thread replies on the must-fix and the no-route fix (`ac0da21`). Gates on `ce491a0`:
lint, checkTs, build, 9,212 tests.

## Blocked on

Nothing. PR 161 isn't merged yet: a PR now targets its branch, or waits for it.

## Next action

1. DONE 2026-12-08: the three threads answered (discussion_r4835807769, _r4835807901, _r4835808045), R0bi7
   re-requested. Also `282e986`: a withdraw's arrival packet is asked under the destination's key after a 400.
2. Retarget PR 163 to `development` once PR 161 merges.
3. `pnpm e2e:leverage` against a server with the leverage profile.
4. Hub PR icon-project/sodax-command-center#195 (draft, base hub #164's branch, `f5cab0e`): the card (tools, flag,
   profile, sources, `leverage/` and `shared/intent/`, `pnpm e2e:leverage`, `leverage:v1` keys, `leverageQuotes`) and
   the MCP as an IF-27 consumer, with two drift notes (drift check covers `/v1/be` only; a partner fee the API adds to
   a withdraw makes every MCP withdraw `SWAP_MISMATCH`). Ready since 2026-12-08 (user), its body saying merge only after #163; update it first if #163 changes.

## Settled — do not re-litigate

1. Out: leverage positions, MPC-relay chains, Bitcoin (user, 2026-12-02).
2. Rebuild with the SDK and compare before signing (user chose it over forward-only).
3. PR 161 is taken as merged (user, 2026-12-02): the intent lifecycle lives in `shared/intent/`, takes a `flow`; no
   product imports another.
4. Cancel as the swap's; a leverage cancel is built here, never by the backend. A withdrawal's cancel is off
   (`sources.ts`, `cancelWithdraw: false`) until a canary run; track reports `cancellable: false` from that table.
5. Seven tools; `sodax_leverage_position` is its own tool (user, 2026-12-02).

## As built, against the plan

- One `"leverage"` product (+ `NOUN`, `SERVICE`), not `deposit`/`withdrawal` products; the op is `record.operation`.
- The vault registry is pinned from `@sodax/types` (`leverageYieldVaults`); the plan's "SDK has none" was wrong.
- NO_SHARES offers the chains that do hold shares, not a call to the position tool.
- The swap catalog moved to `shared/intent/catalog.ts` (the import-boundary test forbids leverage → swap).
- Open, needs a live run: whether the solver oracle prices `lsoda*` shares. If not, the market check is skipped for
  every vault swap; the canary now asserts `usdOut` on a deposit quote.
- Left by the 2026-12-02 review, since fixed in `bd1c261`: a quote's missing fields are asked in one question; the
  token tools name every toolset served; `VAULTS` skips an unpackaged vault; a failed withdraw says `refunding`. Still
  as is: a withdraw's `confirm.send`; the product facts spread over ~9 tables; a withdraw's refund on the hub is
  unconfirmed on canary.
- Not done: canary runs, evals (harness is swap-only and runs paid models), `apiDriftCheck` (covers `/be` only), the
  e2e workflow wiring for `e2e:leverage`.

## Which file answers what

| Question | File | ~tok |
| -------- | ---- | ---: |
| What was asked | `issue.md` | 0.2k |
| What to code, per step: files, changes, done-when, stop signs | `plan-steps.md` | 3k |
| Why: decisions, facts, guards, states, what an agent finds hard | `plan.md` | 6k |

## Landmines

- The intent of a withdraw says `srcChain = hub`; the transaction is signed on the spoke.
- `lsoda*` is already in the swap token list: a swap to it is not a deposit (wrong recipient, wrong `operation`).
- `viem` is a devDependency of the MCP server: never import it from runtime code.
- Leverage prepare now probes the source RPC like the swap (a dead RPC fails before any step); tests stub `blockNumber`.
- Pushed 2026-12-08 to feat/162 (detached `wt-163`): `aebdedb` (F2b), `ad9eac1` (F2a), `46e7a5d` (F4 port), merge `e0794a0` of 161's `34453ac` (relay-data log moved into `keepIntent`, so leverage prepares from Solana log it too; new `shared/intent/prepare.test.ts`). 9,116 tests with Redis. Replies posted on F1, F2a, F2b.
