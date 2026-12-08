# Plan (living)

| ID | Task | Depends | Owner | Done when | Status |
| -- | ---- | ------- | ----- | --------- | ------ |
| T1 | Cross-chain supply/repay (`toChain`, `toAddress`) | - | lead | tests fail with fix reverted; gates | done, reviewed, fixed |
| T2 | Sonic as source, four actions, payout chain, vault tokens | T1 | lead | revert check, gates | done, reviewed, fixed |
| T3 | NEAR storage registration from another family | - | lead | - | deferred (D6) |
| T4 | Tier 1 agent features: position w/o chain, targetHealthFactor, supply "max", liquidation figures | T1 | lead/agent | tests; descriptions | done (D8, D9 scope cuts) |
| T5 | Per-task reviews (T1-T4) | each | review agents | findings fixed | done (T4 reviewed in T7) |
| T6 | Simplification pass | T1-T4 | lead | verified, tests green | done (B1 partial, B2) |
| T7 | Blind reviews A and B, adjudication, fixes | T6 | 2 agents + lead | consolidated report fixed | done; deferrals D14-D19 |
| T8 | Blind agent test through a local server (no signing) | T7 | agent | workflows done without guessing; UX fixes | done; live regression passed |
| T9 | Docs: README, server instructions, landing page, hub card (local) | T2-T4 | lead | check:docs | done |
| T10 | Stacks source (stretch) | T7 | lead | as T2 | not done (D12) |
| T11 | Final gate + FINAL-REPORT.md | all | lead | all gates captured | done (FINAL-REPORT.md) |
