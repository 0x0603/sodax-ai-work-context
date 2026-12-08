# Mission (overnight, 2026-12-07 → 08)

Finish gosodax/sodax-mcp #166 (PR #167, branch `feat/166-money-market-tools`, worktree
`sodax-command-center/repos/client/builders-sodax-mcp-server-wt-166`) to verified, reviewed quality, autonomously.

Requirements (user, this conversation):
- R1 Every money market action and network the pinned SDK (2.3.0-rc.4) supports. Not: Bitcoin, ICON (dropped),
  MPC-relay chains (no SDK bump). Sui supply/repay: no decision; stays off unless a second source for its package is
  found and proven.
- R2 Demo parity: cross-chain supply/repay (done, uncommitted), Sonic as a source (all four), NEAR storage
  registration when the action is signed on another family.
- R3 Agent support: Tier 1 of `../plan-agent-features.md` (position without chain, safe max at a health factor,
  supply "max", liquidation figures; preview if cheap).
- R4 Stacks as a source: stretch, only after R1-R3 pass review.

Boundaries: no git commit or push (global rule: only on the user's explicit word), no GitHub edits, no real
transactions, no credentials to subagents. Notes stay in this context repo.

## Review rules added by the user (2026-12-07, mid-mission)

"bổ sung, thêm rule review, code phải reuse, abstract, tận dụng được các feature khác, bridge, swap, cái gì sdk có
sẵn thì sử dụng,.... không rẽ nhiều nhánh, phức tạp, design mcp đơn giản không đoán code, phải chứng minh từ sdk,
onchain data". Every review (per task, A, B, adjudication) checks:

- Reuse and abstraction over what swap, bridge, leverage and the shared layer already have; no product-local copy.
- SDK first: a helper, encoding, simulation or read the pinned SDK (2.3.0-rc.4) provides is used, not rewritten.
- Few branches: no special-case forks; a simple MCP design.
- Nothing guessed: each behavior cites the SDK source at the pinned tag or on-chain data. Where the SDK leaves a
  gap, the code says so and the gap is shown (file:line in the SDK dist).
