---
type: issue
repo: builders-sodax-mcp-server
github: 159
status: Active
tags: [mcp, swap, bridge, track, next-action, agent-ux, simplification]
updated: 2026-12-01
related_issues: [147, 160, 158, 127, 132, 129, 125, 80]
related_decisions: []
---

# GH-159 Follow sent swaps and bridges from the backend's status, not by reading chains

- Source: https://github.com/gosodax/sodax-mcp/issues/159 (filed by 0x0603 2026-12-01, no parent, gosodax board #1 Backlog)
- Body extended 2026-12-01 with the agent contract; #160 (a broader duplicate that also dropped the pre-sign
  rebuild) closed as its duplicate and removed from the board.
- Related PR: none yet

## Problem

Track works out on its own whether a tx is the build's deposit and where the funds are: six chain-family readers,
claims and holds, relay and hub following, a refund relay. The `nextAction` contract leaves retry counting and
branch picking to the agent, which only the test reference runtime does.

## Scope (as on GitHub)

- Keep: SDK rebuild + byte compare + exact approvals before signing; a TTL store (quoteId/bridgeId → submit-tx data);
  key binding; a light EVM receipt check before submit.
- Remove: the read half of the source adapters (`read`, `seen`, `prunes`, `checkSender`) and `sourceTx.ts`; the build
  half (`prepareSwap`, `cancelStep`, `depositStep`, `sources/types.ts:136-165`) stays as the pre-sign checks. Store
  claims/holds/eviction/per-key caps, relay and hub following, refund relay, and the statuses, decisions and alerts
  that exist only for them.
- Cancel: the API's build still checked against the SDK's; after the wallet sends it, submit via the API and report
  the API's status; no own receipt reads.
- Structure, same PR: typecheck tests (first commit); shared code to one neutral folder, bridge imports nothing from
  `services/swap/`; one toolset table replacing `PROFILES`, `Toolsets`, `ToolModule`, `toolGroup`,
  `STATIC_REGISTRARS` and the `index.ts` flags. Commit order: tests typecheck, moves, track removal, agent contract.
- Agent contract: four flat `nextAction` types with full args; server bounds waits by time; text content leads with
  the instruction; one status set for swap and bridge.
- AC adds: no result asks the agent to count or merge args; an eval script run locally with the runner's own model
  key (happy path, wrong hash, expired quote, cancel; no resend, no loop; results in the PR); `pnpm checkTs` covers
  tests; agree with backend owners which checks submit-tx makes before coding.
- Body revised twice on 2026-12-01: agent contract, then the three gaps (adapter split, cancel, eval runner) and the
  structure items, all in one PR (user: "làm 1 lần luôn").
