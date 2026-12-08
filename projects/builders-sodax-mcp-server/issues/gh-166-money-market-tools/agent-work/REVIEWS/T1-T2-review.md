# Review of T1 + T2 (checkpoint-T2.patch), 2026-12-07

Reviewer: one background agent on the detached review worktree, read-only. Typecheck, lint and 3120 money market
tests passed on its side. Verdict column: mine, after checking each finding against the code and the SDK.

| # | Sev | Finding | Verdict | Fix |
| - | --- | ------- | ------- | --- |
| 1 | P1 | `viem` imported at runtime in `sodax.ts:25` while it is a devDependency: the Docker prod install has no viem, the server fails to load | Confirmed (`pnpm ls viem --prod` empty) | `hubDeposit` takes the SDK's `sonic.deposit` raw tx as `evmSpokeDeposit` takes `evm.deposit`'s; no viem import left. Also the user's rule: SDK first, no re-encoding |
| 2 | P2 | Repay hint ("names it as toChain") offered for a chain `positionTarget` refuses (Bitcoin, ICON, Stacks); position decision says a repay can come from any chain | Confirmed | Hint and decision only for `positionChains()`; a position elsewhere is read-only here |
| 3 | P2 | withdraw/borrow/position args say "the chain/wallet that supplied": wrong once a supply names another position | Confirmed | "the position's chain/owner" wording |
| 4 | P2 | A `toAddress` whose owner can never sign (the sender's hub wallet shown beside the address) is taken | Confirmed for the hub wallet | Refuse a `toAddress` equal to the sender's hub wallet, for supply/repay and payouts |
| 5 | P2 | No test of a Sonic sender with toChain/toAddress (spender and pull must be the sender's router) | Confirmed gap | Test added |
| 6 | P3 | Route encoding duplicated (`routesCalls` vs `ROUTE_ABI`) | Moot after #1 | - |
| 7 | P3 | Text false for Sonic: README:394, README:407, decisions:160, tools:327, server.ts:140, follow.ts:48, decisions header | Confirmed | Reworded |

Checked and correct by the reviewer: deposit to the sender's hub wallet with the target's in the call list; relay
data, `packetIsOf`, `strandedOf`; `hasPoolEvent` topic2; Sonic hub wallet = `getUserRouter`; `hubDeposit` matched
`SonicSpokeService.deposit` byte for byte; relay submit from Sonic only for a payout off Sonic, after `checkSent`;
track entry points (not mined, unseen, reverted, approve hash, smart-wallet batch, repeats); nullable `PayoutRoom`.

The agent was resumed with the user's added criteria (reuse, SDK first, few branches, nothing guessed); its second
report goes to `T1-T2-review-sdk-first.md`.
