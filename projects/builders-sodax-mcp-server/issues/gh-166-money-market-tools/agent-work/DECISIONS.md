# Decisions

- D1 No commits: the global rule allows git commit only on the user's explicit word; checkpoints are patch files
  here (`checkpoint-*.patch`).
- D2 Supply/repay targets only chains a withdraw starts from here (`positionChains`): what the tools put in, they can
  take back out. Stricter than the SDK; the user may lift it.
- D3 MPC chains and the SDK bump are out (user). Bitcoin and ICON out (user).
- D4 Sui supply/repay stays off: a chain-only read of the package is what the swap path refuses; revisit only with
  an on-chain lineage proof of the upgraded package.
- D5 Tier 1 agent features go in #167 (they change the same tools); Tier 2 become follow-up issues (not filed: no
  GitHub edits overnight).
- D6 T3 (NEAR storage registration when the action is signed on another family) deferred. A result's `wallet_send`
  names one chain (`nextAction.ts`), so a NEAR-wallet step before an EVM step needs a change to the shared next-action
  contract for every product; swap and bridge refuse the same case the same way (`checkRecipient`,
  DESTINATION_NOT_READY, recovery "set the recipient up, then tell me"). The SDK's money market does not register
  storage either; the demo's UI gate does. Follow-up: one design for swap, bridge and money market.
- D7 Sonic supply/repay with an approve not yet mined is not simulated (its pull fails until then); atomic, a refusal
  reverts and moves nothing. Once the allowance covers it, the route is simulated by eth_call.
- D8 No per-reserve liquidation price. The SDK has none (only `calculateHealthFactorFromBalances`); the figure needs
  branches for a reserve both supplied and borrowed, one not counted as collateral and e-mode thresholds. The position
  shows `collateralDropToLiquidationPercent` = 1 − 1/HF, which follows from the SDK's own HF formula.
- D9 No `sodax_mm_preview`. A prepare already returns the health factor before and after, and its refusals name the
  largest amount that passes; `sodax_mm_position` gives the max figures at any `targetHealthFactor`. A preview would be
  a second path through the same guards (user's rule: few branches, simple design).
- D10 The Sonic deposit is the SDK's `spoke.deposit` output taken as it is (`skipSimulation`), like the spoke's: the
  earlier byte-for-byte re-encode with viem copied `SonicSpokeService.deposit` and broke the Docker build (viem is a
  devDependency). The SDK refuses to simulate a hub deposit (index.mjs ~30090), so `simulateHubTx` stays.
- D11 Bridge's stored field `depositCalldata` keeps its name (live records in Redis); `markOf` shares the logic.
- D12 T10 (Stacks as a source) not done tonight. It needs a new source family adapter (sign, check and track a
  Stacks deposit and message, as `shared/sources` does per family), which swaps don't have either; R4 was a stretch
  "only after R1-R3 pass review". The SDK has `StacksSpokeService` (deposit at index.mjs 19506), so it is buildable.
- D13 R1+ from the review (build supply/repay with the SDK's `createSupplyIntent`/`createRepayIntent`, raw,
  skipSimulation, which derive both hub wallets and the call list) is a follow-up, not tonight: it replaces the
  pre-existing `mmPayload` + per-family deposit design of PR #167 for every source family.
- D14 A refusal names one bound (reserve cap, vault room, balance, debt) in the guards' order, so an amount can be
  refused twice with two figures. Each figure passes its own bound, and the cap one now stays valid (U1), so there
  is no loop. Offering the smallest of all in one refusal needs the guards to return bounds instead of throwing:
  a follow-up refactor, not tonight.
- D15 Left as they are, with reasons: the MCP SDK's own input validation errors (server-wide, -32602), a fee figure
  for a native "max" (no per-family estimate in the SDK), the supply chain picker's options (shared, no loop),
  asking for a missing toAddress before the reads (every product does), simulating a Sonic route while its approve
  is pending (a revert moves nothing; `eth_simulateV1` support on Sonic unproven).
- D16 A repay larger than the debt when the hub runs it (owner repaid, liquidation) leaves the rest in the sender's
  hub wallet while track says delivered. Pre-existing for own repays. Design: read the Repay event's amount (data
  word 0) beside `hasPoolEvent`, compare with the call list's vault amount, report the remainder like `stranded`
  and alert. Needs a state field and texts: follow-up.
- D17 Owners that can't sign (B2): a Solana PDA needs an ed25519 on-curve check, which needs a curve library
  (`@noble/curves`, in the tree only transitively): a dependency for the user to approve. An EVM contract can be a
  smart wallet that signs; a Sui object id and a 32-byte Injective address aren't provable by format. Mitigated by
  the toAddress texts.
- D18 The no-chain position read costs ~14 hub reads per request (33 cold). Fix candidates: one multicall of the
  user reserve reads, or a lower limit for that read. The SDK's hub-address cache never evicts on any read path.
- D19 Interest margin on the health factor figures (refusal and maxWithdraw/maxBorrow at floor 1) not added: the
  debt grows and the figure shrinks the same way as a cap's, but a withdraw or a borrow refused on the hub moves
  nothing, the texts already call floor 1 the edge and offer targetHealthFactor, and a margin needs each debt's
  APY in the summary.
- D4 update (2026-12-08): the user turned Sui supply/repay on, trusting the SDK (`af49f4c`, other session). The
  package is the RPC's `latest_package_id`, with no second source: `review-followup-2026-12-08.md`.
