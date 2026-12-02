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
