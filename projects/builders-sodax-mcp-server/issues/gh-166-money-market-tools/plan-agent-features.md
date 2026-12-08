---
type: plan
repo: builders-sodax-mcp-server
github: 166
status: Proposed
updated: 2026-12-07
---

# Money market: what would make the tools good for an agent

User, 2026-12-07: "nghĩ thêm cách chức năng để mcp hỗ trợ thật tốt cho agent". Proposals, by what an agent gets
stuck on today. Checked against the code at 28318db plus the uncommitted cross-chain supply/repay.

## Tier 1: small, on the tools that exist

| # | Feature | The agent's problem today | Approach |
| - | ------- | ------------------------- | -------- |
| 1 | `sodax_mm_position` without `chain` | It must know which chain a position is on; a user says "my position" | Derive the address's hub wallet on every chain of its family (an EVM address: every EVM spoke), read them in one multicall, return the non-empty ones |
| 2 | "Safe max" at a health factor | "Borrow as much as is safe" has no tool answer; `maxBorrow` is at HF 1 | `targetHealthFactor` on position (default 1.5 for the shown max); `largestSafe` already takes the floor |
| 3 | Supply `"max"` and percentages | "Supply all my USDC" needs a balance read and maths | `"max"` = balance read at prepare (native: less a gas reserve); `"50%"` for every action |
| 4 | Liquidation figures | It can't explain risk in prices | Per collateral reserve: the price that brings HF to 1 with others fixed; the basket's % drop to liquidation |
| 5 | `sodax_mm_preview` | It prepares (and holds a record) just to see a health factor | The guards and maths of a prepare, no build, no record: HF before/after, the max, the refusal it would get. Like `sodax_swap_price` |

## Tier 2: new tools or reads

| # | Feature | Problem | Approach |
| - | ------- | ------- | -------- |
| 6 | Track by `chain` + `txHash` | A new session lost the `actionId`; nothing follows the action | Without a record: read the relay packet and the pool event, report only; submit only where the relay can read the tx alone (not Solana) |
| 7 | Gas check before signing | A wallet with no native coin fails at send | Read the native balance, compare with the SDK's `estimateGas`; a warning in `confirm`, not a refusal |
| 8 | `sodax_mm_history` | Resuming: what did this address do, did it land | SodaxScan messages by hub wallet, shown, never used to decide (planned in `plan-steps.md` §Later) |
| 9 | Close a position | Exiting needs repays then withdraws in the right order | A plan: repay `"max"` per debt, then withdraw `"max"` per supply, as `call_tool` steps |

## Tier 3

- Amounts in USD (`amountUsd`), converted at the pool's price and shown in both.
- Supply ideas from the wallet: tokens it holds × reserves open to them, with APY and room.

## How to find the rest

Run the fresh-agent eval on the toolset (`pnpm eval`, as gh-159 did for swap and bridge): an agent with only the
server's instructions and a wallet, asked "supply 5 USDC, borrow 1, repay, withdraw". Its trips are the real list.
