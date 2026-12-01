---
type: plan
repo: builders-sodax-mcp-server
github: 152
updated: 2026-11-30
---

# Plan

## Goal

A coding agent working on sodax-mcp knows the layout, the patterns and the rules the
code depends on, at a small and lasting token cost. Reading the whole repo is not an
option: `src/*.ts` is ~429 KB (~113k tok), tests ~365 KB, `README.md` ~43 KB (~11k tok).

## Approach

Three layers:

1. **Always loaded**: root `AGENTS.md`, ~5 KB (~1.3k tok). `CLAUDE.md` is a shim.
2. **On demand**: `docs/kb/traps.md`, each entry tagged with the files it concerns, so
   `rg <file> docs/kb/traps.md` returns only the relevant traps.
3. **Code and tests**: each invariant cites the test that holds it; the test is the spec.

Kept true by a CI check and by the rule that a lesson ships with its fix.

Models:

- `gosodax/sodax-sdks` (public, copy freely): the `CLAUDE.md` shim (`@AGENTS.md` first
  line), `scripts/check-ai-dev-files.mjs` (shim, size cap, volatile-text ban, routed
  paths exist), the "no counts, no issue-era history" rule, and the shape of
  `packages/sdk/AGENTS.md` (Architecture, Source Map, patterns, Adding Or Changing
  Features; feature detail lives in `docs/`, which the guide only points to).
- `icon-project/sodax-backend` (private, ideas only, copy no text): invariants written
  as rules. Avoid its twin 56 KB `AGENTS.md` + 95 KB `CLAUDE.md` (~40k tok per session,
  free to drift apart).

## `AGENTS.md` sections

1. Commands and when to run each (lint, checkTs, test, build; live checks
   `check:drift` / `check:docs` / `test:contract` and `SODAX_ENV`).
2. Architecture, one line per piece: transport (`index.ts`) → `server.ts` → `tools/`
   → `services/`; profiles pick the tool set; the swap and bridge flows.
3. Source map, one line per directory.
4. Patterns: registering a tool, next-action decisions, upstream errors (logged, not
   returned), chains and tokens from config.
5. Adding a tool: steps, plus the docs it touches (README section, `sodax-sdks`
   `docs/sodax-mcp.mdx`).
6. Invariants: the 8 from the issue as prohibitions, each with file + test.
7. Definition of done.
8. Feature detail: point to README sections (Swapping, Profiles, …); read README by
   `rg "^## "`, never whole.
9. Maintaining this file: lesson ships with its fix; no counts or current-state claims.

## Base and open PRs (decided 2026-11-30)

- Base `origin/development`; #152 merges first. It cites only merged code, which the CI
  path check enforces anyway.
- Six open PRs change what the guide describes: #138 next-action (patterns, tool
  registry), #150 bridge on top of #138 (`services/bridge/`, the shared-relay-message
  invariant), #145 track to arrival (delivered-proof invariant), #146 drop SSE
  (transport line), #137 Redis quote store, #155 API key keyset. Each adds its own
  lines after merging `development` in. Stacking #152 on them, or waiting, was rejected.
- Traps from fix rounds on unmerged branches cite the PR, not the commit (squash merge
  drops branch commits).
- Issue body synced: architecture, patterns, steps to add a tool; the sodax-sdks model;
  open PRs add their own part.

## Steps

0. Sync the issue body. Worktree `repos/client/builders-sodax-mcp-server-wt-152` on new
   branch `docs/152-agent-guidance` from `origin/development` (the main clone sits on a
   stale `feat/89-swap-docs`).
1. Gather, read-only: the `fix` commits on `development`, keep those whose body explains
   a cost; for each invariant find its file and test on `development`. An invariant with
   no test: stop and ask, don't add tests on my own.
2. Write `AGENTS.md`, `CLAUDE.md`, `docs/kb/traps.md`, the `CONTRIBUTING.md` rule.
3. Port `check-ai-dev-files.mjs` from sodax-sdks, add cited-path existence for
   `AGENTS.md` and `docs/kb/`, wire it into `package.json` and `ci.yml`.
4. Verify (below).
5. `/simplify`, `/code-review`, fix, then wait for "commit push". PR body `Closes #152`.

## Verification

- The check passes on the real tree and fails when one cited path is broken and when
  `CLAUDE.md` drops the import. Run it before every push (it can match its own docs).
- `wc -c AGENTS.md` near 5 KB.
- No internal hosts, private repo text or unannounced addresses (public repo).
- A fresh agent given a small task that touches one invariant keeps it.

## Risks

- 5 KB budget vs the added sections: one line per idea, point instead of explain; ask
  before going well over.
- Hub card overlap: `AGENTS.md` is code-level; the hub card keeps cross-repo
  interfaces. Trimming the hub card is a separate hub PR, if at all.
