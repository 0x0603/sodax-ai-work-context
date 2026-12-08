# T7 blind review B (adversarial), 2026-12-08

Reviewer: background agent on wt-166-review = checkpoint-T6.patch, read-only; 16 read-only probes in the
scratchpad (`reviewB/`). 472 money market tests pass on its side.

| # | Sev | Finding | Verdict | Outcome |
| - | --- | ------- | ------- | ------- |
| B1 | P1 | A hub wallet of the signer on another chain (shown by position reads and prepare results) is taken as `toAddress` for a supply target or a payout: funds lost. `H_arb` has no code on Arbitrum; the factory is Sonic-only | Confirmed (A1) | As A1 |
| B2 | P2 | A position owner that can never sign: a Solana off-curve PDA, a 32-byte Injective contract, a Sui object id, an EVM contract | Confirmed for a Solana PDA by its probe; others not provable by format | Texts say the owner must be a wallet's own address; an on-curve check needs a curve library (a dependency for the user to approve) (D17) |
| B3 | P2 | `toChain` typo on supply/repay: recovery sets `chain` (loop, or signing on the wrong chain) | Confirmed (A2) | As A2 |
| B4 | P3 | Every chain unread (Sonic RPC down) still says "no position on any chain", status ok, done | Confirmed | None read is CHAIN_UNAVAILABLE; partial: counts only the chains read; tests |
| B5 | P3 | Chain-less read: 33 Sonic RPC calls cold, 14 warm, vs ~2 with a chain; the SDK's `hubAddressMap` never evicts | Confirmed cost; the SDK cache growth is the SDK's, on any read | Not done (D18) |
| B6 | P3 | Sonic supply/repay deposit not checked (to, route calldata, value), and not simulated while an approve is pending | Confirmed (A3) | As A3 |
| B7a | P3 | Supply "max" text: a balance that grows doesn't fail the deposit | Confirmed (A8) | As A8 |
| B7b | P3 | `targetHealthFactor` without a chain is silently ignored | By design: without a chain there are no max figures to bound | Unchanged; the description says "With a chain" |
| B7c | P3 | Repay above the debt at run time leaves the rest in the sender's hub wallet; track says delivered (unverified on the fork's pool) | As A4 | D16 |
| B7d | P3 | A 64-hex `toAddress` is taken for a Sui or NEAR position (a pasted key would go to the Sonic RPC) | Consistent with payouts: a chain named takes its own address forms | Unchanged |

Held: address-family mismatches, 64-hex on EVM, `0x…` NEAR, case variants, "max" spellings and native refusal,
wrong-hash cases on Sonic, relay hand-over (pre-read, 1 h cache, STALLED), API key isolation, pool event topics for
another position, spoke deposits via the SDK dispatcher, health factor bounds, vault tokens only on Sonic, partial
chain failures.
