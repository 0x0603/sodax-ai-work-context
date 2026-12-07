---
type: brief
repo: builders-sodax-mcp-server
github: 162
status: Active — PR 163 open (base: PR 161's branch), head `6a74448`
next: retarget PR 163 to `development` once PR 161 merges; canary run (`pnpm e2e:leverage`); hub docs PR
related_issues: [159, 147, 79]
updated: 2026-12-02
---

# Leveraged yield tools · brief

## State in five lines

All seven tools are coded in the worktree `repos/client/builders-sodax-mcp-server-wt-162` on branch
`feat/162-leverage-yield-tools` (base `5b9b9a8`), committed as `33cbeb5` and pushed. Gates green: lint, checkTs,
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

## Blocked on

Nothing. PR 161 isn't merged yet: a PR now targets its branch, or waits for it.

## Next action

PR 163 (gosodax/sodax-mcp) is open against PR 161's branch: retarget it to `development` once PR 161 merges. Then run
`pnpm e2e:leverage` against a server with the leverage profile, and a hub docs PR (repo card tools + profile, `IF-nn` row for `/v1/leverage-yield/*`); the child repo has no `docs/kb/`.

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
- Left by review (judged out of scope or a design call): splitting `sodax_leverage_quote` per action (missing
  token/chain reports INVALID_AMOUNT); token-tool wording that names swap tools on a leverage-only connection; a
  withdraw's `confirm.send`; `VAULTS` built at import (an unknown asset in a config bump stops boot); the product facts
  still spread over ~9 tables; whether a failed withdraw on the hub refunds itself (track ends it as `held`).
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
