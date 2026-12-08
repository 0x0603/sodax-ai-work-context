---
type: brief
repo: builders-sodax-mcp-server
github: 152
status: Active
next: PR #157 up to date with development at 59a600e (2026-12-08); wait for review. Whichever of #146 and #157 merges second drops the two SSE traps and the legacy SSE line; #161 rewrites the cited paths and invariants (the check fails there)
updated: 2026-12-08
---

# GH-152 Agent guidance · brief

**The entry point. Read this, then open the one file the map points at.**

## State

- 2026-12-08: merged development (05cea57, no conflicts) and updated AGENTS.md for bridge, `nextAction`,
  the key check and the Redis store (59a600e). #137, #138, #150 are merged now, so they are no longer deferred.
- Committed 7dc67ec (signed) and pushed 2026-11-30; PR #157, `Closes #152`. Worktree
  `sodax-command-center/repos/client/builders-sodax-mcp-server-wt-152` on `docs/152-agent-guidance`
  (from `origin/development` a36489d).
- Files: `AGENTS.md` (~4 KB), `CLAUDE.md` shim, `docs/kb/{README,invariants,traps}.md` (8 invariants,
  16 traps), `scripts/checkAgentDocs.ts` + test (no CLI, no package.json change), a `CONTRIBUTING.md` section.
- Gates: checkTs, build, 1356 tests green. Lint fails only on `server.json`, pre-existing on
  development and untouched here. The check was shown to fail on a broken cited path, a
  `CLAUDE.md` without the import, an uncited trap and a renamed test an invariant names.
- Issue body synced 2026-11-30 (architecture, patterns, steps to add a tool; open PRs add their own part).

## Next action

Watch PR #157: CI (Build and Test will be red on lint from `server.json`, pre-existing) and review comments.
/simplify and /code-review were done before the commit (skipped: preamble-prose check, pnpm script-name check).

## Settled — do not re-litigate

- Guidance in the repo, not this context repo.
- Layout follows the hub KB standard (`sodax-command-center/docs/kb-standard.md`): invariants live in
  `docs/kb/invariants.md`, not inside `AGENTS.md`; `AGENTS.md` points to them. The issue said
  "invariants in AGENTS.md"; the hub standard won, mention it in the PR.
- The check runs inside `pnpm test` (so pre-commit and CI both run it); no separate CI step.
- Base `development`, cite merged code only. Not on development yet, so left to their PRs:
  the stale failed/abandoned-record rule (#150 `src/services/bridge/track.ts`), next-action patterns
  (#138), delivery proof from the relay (#145), the SSE line (#146 should drop the SSE traps).
- Single root `AGENTS.md`; sodax-backend guidance is private (ideas only).

## Which file answers what

| Question | File | ~tok |
| -------- | ---- | ---: |
| What the issue asks | `issue.md` | 0.6k |
| Sections, steps, base decision | `plan.md` | 1.6k |
| Result | `outcome.md` | — |

## Landmines

- The main clone sits on a stale `feat/89-swap-docs`; work only in the `-wt-152` worktree.
- The repo is now `gosodax/sodax-mcp`; the hub path is still `repos/client/builders-sodax-mcp-server`.
