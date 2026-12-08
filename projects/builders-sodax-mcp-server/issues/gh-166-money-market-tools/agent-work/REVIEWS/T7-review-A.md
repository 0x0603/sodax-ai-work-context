# T7 blind review A (correctness, architecture), 2026-12-08

Reviewer: background agent on wt-166-review = checkpoint-T6.patch, read-only, live read-only probes in the
scratchpad. Gates green on its side (9,722 tests). It found no P0/P1. Builds byte-identical to the SDK's raw
supply/repay/withdraw/borrow for Sonic and spoke sources, own and other positions; the hub simulation accepts a
supply into another position; no-chain read covers 19 chains in ~3.7 s.

| # | Sev | Finding | Verdict | Outcome |
| - | --- | ------- | ------- | ------- |
| A1 | P2 | `toAddress` refused only when it equals the signer's hub wallet on the signing chain; the signer's hub wallet of another chain (shown by the no-chain read) passes, and a supply to it is locked for good; same for a payout to the Sonic hub wallet | Confirmed (B1 the same) | `checkNotHubWallet` reads the signer's hub wallet on every chain its address is one on (`addressChains`), for a supply/repay target and a payout; tool texts say a hubWallet is never a toAddress; tests |
| A2 | P3 | A mistyped `toChain` on supply/repay resolves with field `chain`: the recovery sets the signing chain | Confirmed (B3) | `resolveChain(..., "toChain")`; test |
| A3 | P3 | From Sonic the deposit's target isn't checked, and with an approve pending nothing simulates it | Confirmed (B6) | The Sonic deposit must go to the wallet router (`hubWalletRouter`, the SDK config's); test. Simulating with an approve pending: not done, a revert moves nothing (D15) |
| A4 | P3 | A repay above the debt at run time (debt shrank: owner repaid, liquidation) leaves the rest in the sender's hub wallet; track says delivered | Plausible, pre-existing for own repays; needs a new state field | Not done (D16): design recorded |
| A5 | P3 | A NEAR named account that doesn't exist is taken as the target position | Confirmed | `checkOwnerExists`: a NEAR name with no account is refused as a position owner; implicit accounts taken; tests |
| A6 | P3 | `buildMmDeposit` repeats `buildNonEvmDeposit` and casts the whole parameter object | Confirmed | One `sdkDeposit` (value-only casts, bounded) behind `buildNonEvmDeposit` and `buildMmDeposit` |
| A7 | P3 | `chainsOf` re-implements the 64-hex refusal and chain discovery (leverage has `depositChains`); its SECRET_REJECTED rethrow looks dead | Partly: the 64-hex refusal says something else here (a Sui address is 64-hex, which leverage's isn't); the rethrow was dead | `addressChains` split out (reused by the hub wallet check), dead rethrow removed; refusal kept |
| A8 | P3 | Supply "max" text: "if it changes before the send, the deposit fails"; only a fall fails it | Confirmed (B7a) | "if it falls ... if it grows, the rest stays in the wallet"; test |
| A9 | P3 | Track texts say "the user's position/debt" for another position | Confirmed | Names the other position; test |
| A10 | P3 | README:421 "chain is required"; README:426 and the track description promise "the relay's status", none from Sonic | Confirmed | README and track description: relay status where the relay carries it |
| A11 | P3 | A failed relay hand-over from Sonic after the pool ran returns UPSTREAM_UNAVAILABLE, hiding that the pool did it | Confirmed | The hand-over failure says the pool did the action; test |
| A12 | P3 | An older instance misreads new records during a rolling deploy | Not applicable: no money market record exists in production (#167 unmerged, tools off by default) | Recorded |
| A13 | nit | Under HF 1, "every collateral price falling by 0% takes it there" | Confirmed | Drop sentence only above 1; test |

Not proven by the reviewer: the Sonic hub simulation's success path (needs a funded wallet), the relay taking a
146 submit live, Aave's repay cap on SODAX's pool (A4), NEAR name registration (A5).
