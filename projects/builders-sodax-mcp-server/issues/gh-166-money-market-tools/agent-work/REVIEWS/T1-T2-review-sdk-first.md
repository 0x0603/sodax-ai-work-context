# Review of T1 + T2 against the user's added rules (reuse, SDK first, few branches, nothing guessed)

Same agent, resumed with the rules on 2026-12-07. It repeated the P1-P3 of `T1-T2-review.md`, then added:

| # | Sev | Finding | Verdict | Outcome |
| - | --- | ------- | ------- | ------- |
| R1 | P2 | `hubDeposit` copied `SonicSpokeService.deposit` (index.mjs 27488-27546) and compared the SDK against the copy: never fails at runtime, guards no input | Confirmed | `buildMmDeposit` calls the SDK's `spoke.deposit({ raw: true, skipSimulation: true })`, which dispatches hub vs EVM itself (index.mjs 30182-30195); `hubDeposit`, the encoders and the fork are gone (D10) |
| R1+ | - | Go further: `createSupplyIntent`/`createRepayIntent` (raw, skipSimulation) derive both hub wallets and the call list | Plausible, pre-existing design | Not done overnight: replaces `mmPayload` + the hub-wallet plumbing of every source family. In the final report as a follow-up |
| R2 | P3 | Vault-token rule hand-written; the SDK has `config.isSodaVaultHubAsset` (index.mjs 18076), equal on all 244 tokens | Confirmed | `isVaultHubAsset` in `sodax.ts`, used by `vaultShares` and `reserves.ts` |
| R3 | P3 | Hub-vs-spoke approve spender written in bridge and money market | Confirmed | `approveSpender` in `shared/sources/evm.ts`, used by both |
| R4 | P3 | `hubCalldata` mark repeats bridge's `depositCalldata` mark | Confirmed | `markOf` in `shared/sentTx.ts`, used by both; field names kept (D11) |
| B1 | P3 | `prepare.ts` forks on `hub` eight times | Confirmed (now six) | T6 target |
| B2 | P3 | `track.ts` forks on hub four times | Confirmed | T6 target |
| B3 | P3 | `held`/`available` always null together; two null checks | Confirmed | `PayoutRoom` is a union; one check |
| U1 | P2 | "the relay keeps one row per transaction" is unbacked; a resubmit after restart could error every later track | Confirmed as unbacked | `relayFromHub` reads the relay's packets first (shared `packetsOf` with `status`) and hands over only when there are none, as the spoke path does; tests |
| T | P3 | `prepare.ts`/`sources.ts` headers say every Sonic action is simulated | Confirmed | Reworded |

Checked and correct by the reviewer: a route with an unapproved pull reverts whole (read-only `eth_call` on Sonic);
SDK behaviour relied on (deposit to sender's hub wallet, target's in the call list, no relay for a Sonic supply or
repay, relay only for a Sonic payout elsewhere, plain transfers on Sonic, approve spender = router); the SDK has no
hub simulation, so `simulateHubTx` fills a real gap.
