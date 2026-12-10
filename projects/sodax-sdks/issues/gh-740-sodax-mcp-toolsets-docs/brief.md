---
type: brief
repo: sodax-sdks
github: 740
status: Active
next: PR #741 stays draft; mark ready and merge only after the sodax-mcp release with the toolsets switched on (see Before merge)
related_issues: [644, 166, 162, 159, 147]
tags: [docs, sodax-mcp, money-market, leverage, bridge]
updated: 2026-12-08
---

# GH-740 SODAX MCP docs: bridge, leverage yield and money market tools · brief

## State in five lines

- Issue gosodax/sodax-sdks#740 (Task, assigned 0x0603, board Sodax #1 "In progress", sub-issue of gosodax/sodax-mcp#119).
- Source of truth: sodax-mcp branch `feat/166-money-market-tools` (PR #167, 2364a5a), which stacks #161 and #163 on `development`.
- Worktree `repos/client/sodax-sdks-wt-740`, branch `docs/740-sodax-mcp-toolsets` off `origin/main` 1c58ed13.
  Draft PR gosodax/sodax-sdks#741, one signed commit 181a1419 (6 docs pages). `plan-approved` applied by the user.
- Plan comment posted (issuecomment-7506606231, spec revision 2026-12-08T05:04:05Z). Docs rewritten short per write-docs: shared
  "Acting for a user" section, one short section per toolset, scopes/errors/statuses linked to the MCP README, no thresholds copied.
- Docs lane only: `@sodax/skills` edits reverted (out of lane, now a spec non-goal). 6 pages changed.
- Gates green: check:docs-nav, check:docs-pages, check:docs-examples, mint 4.2.794 validate + broken-links.
  review-docs self-review done (one fix: submit_and_track wording for Sonic sources). PR body drafted in the session scratchpad.

## Blocked on

- The sodax-mcp release: prod was 2.0.0 with swap tools only on 2026-12-08.

## Before merge

- `/api` on mcp.sodax.com lists the bridge, leverage and money market tools (AC1); drop a section whose toolset is still off.
- `/health` shows `apiKeyVerification.mode: enforce`, or the api-keys row "Yes" overstates it.
