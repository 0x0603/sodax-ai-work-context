---
type: issue
repo: builders-sodax-mcp-server
github: 152
status: Active
tags: [agent-guidance, agents-md, docs, ci]
updated: 2026-11-30
related_decisions: []
---

# GH-152 Agent guidance: AGENTS.md with invariants, a traps file, and a CI check

- Source: https://github.com/gosodax/sodax-mcp/issues/152 (my issue, opened 2026-11-26)
- Started: 2026-11-30
- Related PR: https://github.com/gosodax/sodax-mcp/pull/157

## Problem

`README.md` is for users and operators, `CONTRIBUTING.md` for branches and releases.
Nothing tells an agent the rules the code depends on but can't show (backend record is
not proof of a deposit, byte-for-byte rebuild before signing, a deposit sharing its tx
with another relay message is never submitted). They live in code comments and
reviewers' heads, so each new session can break them again.

## Acceptance Criteria (as written in the issue)

- `AGENTS.md` ~5 KB: commands, layout, definition of done, invariants. Points to source
  instead of copying values.
- Invariants, each citing a file and a test: backend record is never deposit proof;
  no tx returned for signing unless rebuilt and byte-identical; upstream text passes a
  schema, error text is logged not returned; deposit submitted only when its tx carries
  no other relay message; once a deposit is claimed, never told to get a new API key;
  failed/abandoned backend record is stale, ask the relay; no chain or token list in
  feature code; nothing reported delivered without on-chain or relay proof.
- `CLAUDE.md` imports `AGENTS.md`, nothing else unless Claude-specific.
- `docs/kb/traps.md` seeded from `fix` commits that explain a cost; each cites a commit/PR.
- CI fails on a missing cited path or a `CLAUDE.md` that no longer imports `AGENTS.md`.
- `CONTRIBUTING.md` says a lesson ships with its fix.
- Nothing private: the repo is public.

Out of scope (per the issue): task skills, automated review of guidance against source.

Scope added 2026-11-30 (see `plan.md`): `AGENTS.md` also carries architecture,
patterns and adding-a-tool, modeled on `sodax-sdks/packages/sdk/AGENTS.md`. The issue
body does not say this yet.
