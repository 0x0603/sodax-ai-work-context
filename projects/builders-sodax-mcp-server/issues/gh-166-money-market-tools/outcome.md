---
type: outcome
repo: builders-sodax-mcp-server
github: 166
updated: 2026-12-08
related_issues: [162, 163]
---

# Money market tools · outcome

- PR: gosodax/sodax-mcp#167 (base `feat/162-leverage-yield-tools`; retarget to `development` when #163 merges).
  2026-12-08: `3704fdc` pushed (overnight mission: cross-chain supply/repay, Sonic, position without a chain,
  review fixes; `agent-work/FINAL-REPORT.md`), PR body updated. `765ffe5` pushed (dual-review fixes,
  `review-dual-2026-12-08.md`), PR body updated. Still CONFLICTING with its base.
- Hub PR: icon-project/sodax-command-center#191 (repo card: toolset, payout bounds, SDK e-mode bug; IF-36 consumer).
  2026-12-08: `dc02bab` (Sonic, cross-chain positions, gotchas: no SDK hub simulation, caps grow with interest,
  viem devDependency, NEAR storage), PR body updated. `efe9bc1` and `7c50ca8`: NEAR name and rate limit gotchas,
  IF-36 lists NEAR's `get_rate_limit` view; body updated.
- Not yet run with a real transaction: the canaries go in PR #167 before the flag is switched on.
