---
type: process
repo: builders-sodax-mcp-server
github: 166
tags: [money-market, agent-test, canary, tx-hash]
updated: 2026-12-09
---

# Naive-agent test on Docker, real funds (2026-12-09)

Image built from `wt-166` at `4719758` plus the uncommitted /code-review fixes, run on port 3166 with
`SODAX_MONEY_MARKET_TOOLS_ENABLED=true SODAX_ENV=canary API_KEY_ENFORCEMENT=off`. Client: one MCP session per run,
paced under the 60/min/IP limit. Real txs from the canary wallet (`~/.sodax-canary-test.env`) on Base, payouts to
Arbitrum. Harness and full call log: session scratchpad (`agent.mjs`, `agent-log.jsonl`), not kept.

## Real runs, all delivered

Supply 0.6 USDC (Base), borrow 0.1 USDC paid on Arbitrum (arrival confirmed), repay "max", supply 0.0001 ETH,
withdraw ETH signed 330 s after `expiresAt`, withdraw USDC "max" paid on Arbitrum. Balances after match to the unit
(Arbitrum 1.183465 USDC, Base 0.280952 USDC). One relay submit per tx, even with six parallel tracks (case and
whitespace variants).

## Hash binding that held

EVM: approve hash `no_log`; other users' supply, withdraw and swap on Base `other`; reverted `reverted`; no-log tx
`no_log`; invented or other-chain hash `pending/not_mined` up to `UNSEEN_MS` (2 min); malformed, 63 hex, no 0x,
Solana signature `INVALID_TX_HASH` format; supply hash under the borrow id and the reverse `other`. Solana record: the
user's own older borrow and another supply `other` (packet check). Another key: `QUOTE_KEY_MISMATCH`. No crash, no
restart.

## Findings

1. **withdraw "max" refused (High).** `mmUserSummary` takes `underlyingBalance` from the SDK's `formatUserSummary`,
   projected to now, ahead of the latest hub block. The hub simulation then withdraws more than `balanceOf` and
   refuses: `MONEY_MARKET_REJECTED/hub_refused`, terminal. Proven with real ETH on Base ("max" refused, "0.0001"
   ready) and on Sonic (sodaS: MCP 12837.647801999628 vs on-chain 12837.647801987345). Hits every 18-decimal token,
   and 6-decimal positions large enough to earn one unit in the gap. The position's `maxWithdraw` carries the same
   figure when no debt bounds it. Fix: clamp each row's `supplied` to the aToken `balanceOf` of the hub wallet
   (`hubBalances`, one multicall) in `mmUserSummary`.
2. **Solana signature handed to the relay unread (Medium).** `checkSent` returns `ok` for non-EVM, and the relay's
   submit succeeds without reading the chain (intent-relay `apps/lambda_api/index.py` `submit_txn`). An invented
   signature gave `pending/submitted` and would wait 45 min, then `stalled`. A real signature of another Solana
   action with no packet yet would be submitted with this record's `data`; the Solana verifier attaches `data`
   unchecked and the relay dedups on `chain:tx_hash` with two attempts. What the hub does with mismatched data is
   unverified: relay and contract side go to AuditMap, not public issues. Fix in MCP: read the Solana tx before
   submit (not found, failed, no connection event carrying keccak of the record payload).
3. **Supply/repay `toAddress` = another user's hub wallet accepted (Medium impact, rare).** `checkNotHubWallet`
   checks the signer's own hub wallets only; a deployed hub wallet of anyone else passed (`ready`). Nobody signs for
   it on the position's chain: the supply is lost. Fix: refuse a `toAddress` whose Sonic code is the hub wallet's.
   A token contract as `toAddress` also passed; refusing contracts would block Safe users, so left as is.
4. **Dust debt after repay "max" (Low).** 0.000000007 USDC left; repay "max" and repay 0.000001 both refused as
   "owes no USDC". Withdraw "max" still returns everything but the dust. Fix: the message only.
5. **One tx delivered under two records (Low).** Identical prepares build the same payload, so the twin record (never
   signed) also reports `delivered` for the one deposit. No funds at risk; not worth a tx-to-record index now.
6. **Nits.** `chain: 8453` (number) is a schema error though the description says EVM chain id; an all-uppercase
   EVM address is refused; "max" on borrow gets the generic format message; an unknown EVM hash is labelled
   `not_mined`.
7. **Pre-existing, all products.** `MAX_RECORDS` 10,000 is global: one key at 60/min per IP can fill it and block
   every prepare. A per-key cap fixes it; separate issue.

No `docs/kb/` in this repo.
