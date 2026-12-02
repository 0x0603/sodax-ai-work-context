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

Hub PR: to check when #161 is ready for review: the repo card (tools, statuses, Redis keys, `pnpm eval`) and IF-26
(the MCP no longer reads relay packets or the hub for bridges; it now calls `/swaps/intents/packet`).
