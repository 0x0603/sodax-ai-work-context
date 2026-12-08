# Final report: overnight mission on gh-166 (money market tools)

Date: 2026-12-08. Written before any commit; on the user's word it was pushed the same day as PR #167 `3704fdc` and hub PR #191 `dc02bab`.

## Where the work is

- Code: worktree `builders-sodax-mcp-server-wt-166`, uncommitted on top of PR #167 head `28318db`. 38 files,
  +1.85k/-0.33k. Full diff: `checkpoint-T7.patch` (the earlier patches are the steps on the way).
- Hub card: `sodax-command-center.worktrees/builders-mcp-money-market`, `docs/repos/builders-sodax-mcp-server.md`
  and the regenerated `docs/repos/README.md`, uncommitted (PR #191).
- Final gates, 2026-12-08: lint, checkTs, 9,737 tests in 90 files, build, check:docs. All pass.
- Every fix is revert-checked: put the old code back and at least one test fails. 19 checks in the last round,
  every one fails as it should (one passed at first, so its test was tightened and checked again).
- Live, read-only regression through a local stdio server (no key, nothing signed or sent):
  - A Sonic S supply over the cap is offered 937,540.43 S. The same figure prepared 40 s later passes the cap check
    and stops at the vault's room (933,878.85, D14), and that figure prepares `ready`.
  - `sodax_mm_markets` shows that same 933,878.85 as the Sonic S room, `supply: null` for Sui USDC, and the
    reserve's cap as the USDC room on every chain.
  - The position read without a chain lists 14 chains in `chainsRead`.
  - A NEAR name nobody holds is refused as a position owner.
  - The signer's Base hub wallet is refused as a supply target on Arbitrum and as a withdraw recipient.

## What was done, by task (PLAN.md)

- T1: supply and repay into another chain's or another address's position (`toChain`, `toAddress`).
- T2: Sonic as a source for all four actions and as a payout chain, the vault tokens included.
- T4: position read without a chain, `targetHealthFactor`, the collateral drop to liquidation, supply `"max"`.
- T5, T6: reviews of T1 and T2, and a simplification pass:
  - every deposit is built by the SDK's own `spoke.deposit`, so viem is no longer imported at runtime;
  - `approveSpender` and `markOf` are shared with bridge;
  - track is split into `FROM_SPOKE` and `FROM_HUB`.
- T7: two blind reviews (A, B), adjudicated in `REVIEWS/T7-review-A.md` and `T7-review-B.md`.
- T8: blind agent test through a local server, adjudicated in `REVIEWS/T8-usability.md`.
- T9: README tool table, server instructions, landing page, hub card.

## Fixed after the T7 and T8 reviews

- A supply cap or borrow cap figure no longer loops:
  - the check is the pool's, against the cap now;
  - every figure offered (refusal, markets room, position maxima) leaves 35 minutes of interest at the APY.
- The signer's hub wallet is refused as a target or recipient on every chain its address is one on, not only the
  signing chain.
- A Sonic deposit must go to the SDK config's wallet router.
- A NEAR named account that doesn't exist is refused as a position owner. Implicit accounts are taken.
- Position read without a chain:
  - `chainsRead` lists the chains read; none read at all is `CHAIN_UNAVAILABLE`, not "no position";
  - the text names the user's other wallet families.
- Markets: `supply: null` on a chain no supply starts from here, and `supply.room` is the smaller of the vault's
  room and the reserve's cap.
- `toChain` errors name `toChain`.
- The 64-hex refusal names the track tool of its own product (`TRACK_TOOL`).
- From Sonic, a failed hand-over to the relay says the pool already did the action.
- Texts:
  - withdraw `"max"` is one token;
  - supply `"max"` says what happens if the balance changes before the send;
  - the health factor drop sentence appears only above 1;
  - track names whose position it was;
  - the partner fee hint covers borrows;
  - the not_found question is put to a person, with no tool names (shared track decisions);
  - the burn address refusal covers a position owner;
  - refusals point to the no-chain read and to supply.
- One `sdkDeposit` behind both deposit builders.

## Deferred, with reasons (DECISIONS.md)

- D6: NEAR storage registration when the action is signed on another family.
- D12: Stacks as a source (a new source family adapter).
- D13: build supply and repay with the SDK's `createSupplyIntent` and `createRepayIntent`. This refactors
  pre-existing design.
- D14: one refusal offering the smallest of all bounds. The guards would need to return bounds instead of throwing.
  There is no loop meanwhile, and markets already shows the smallest room.
- D15: left as they are:
  - MCP input validation errors (server-wide);
  - a fee figure for a native `"max"`;
  - the chain picker;
  - asking for a missing toAddress first;
  - simulating Sonic with its approve still pending.
- D16: a repay larger than the debt when the hub runs it leaves the rest in the sender's hub wallet. This is
  pre-existing; the design is recorded and needs a new track state.
- D17: owners that can't sign (a Solana PDA). The check needs a curve library, which is a dependency for the user to
  approve. Mitigated by the toAddress texts.
- D18: the cost of the no-chain position read (about 14 hub reads).
- D19: no interest margin on the health factor figures. A refused withdraw or borrow moves nothing.

## Waiting on the user

- Say the word to commit and push PR #167, then update its body. The same goes for hub PR #191 (the card) and this
  context repo.
- Sui supply and repay: needs a second source for the package id (D4).
- `@noble/curves`, pinned, for the Solana PDA check (D17), if wanted.
- MPC chains stay with `task-mpc-relay-chains`, with no SDK bump. Bitcoin and ICON are dropped.

## Housekeeping

- The review worktree `builders-sodax-mcp-server-wt-166-review` is removed. The driver `.t8-driver.mts` is deleted.
  The revert scripts live only in the session scratchpad.
- The repo has no `docs/kb/`. Its lessons went to the hub card: the cap that grows with interest, the SDK's
  hub-simulation gap, and viem as a devDependency.
