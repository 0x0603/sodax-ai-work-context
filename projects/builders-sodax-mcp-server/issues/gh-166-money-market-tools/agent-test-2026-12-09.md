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

## Fixes in `wt-166` (2026-12-09, pushed as `46e5110`)

On top of `9ce8de6`. 11,462 tests; each new test fails with its fix reverted; tsc, lint and the contract tests
(live Sonic and Solana) pass. Re-run on the rebuilt image, port 3166.

- **1, withdraw "max".** `mmUserSummary` caps each row's `supplied` at the aToken `balanceOf` (`hubBalances`, one
  multicall, only when a row has supply). Docker: "max" on Sonic SODA, S and sodaS now `ready` (were refused); the
  canary's Base ETH "max" `ready`.
- **3, anyone's hub wallet as `toAddress`.** `isHubWallet` reads `beacon()` on Sonic through multicall: a deployed
  hub wallet names the wallet factory (`hubConfig.addresses.hubWallet`) or the wallet router (Sonic users'). Checked
  live: both kinds `true`; an EOA, the lending pool and an address with no code `false`. The guard moved to
  `shared/sides.ts` `checkNotHubWallet(address, own, field)`; money market (supply, repay, withdraw, borrow) and the
  leverage withdraw use it. Sibling: a leverage deposit's result names the hub wallet as `toAddress`, so a withdraw
  to it was the same loss; swap and bridge show no hub wallet and are left alone. An undeployed hub wallet of someone
  else has no code and still passes; the signer's own is caught by address.
- **2, Solana signature read first.** `SourceAdapter.readSent`, Solana's only: `getSolanaTx` (the SDK's
  `connection`, `confirmed`, v0) and the connection program's instruction, outer or inner, must carry keccak of the
  record's payload. `null` is `unseen` (2 min grace), a failed tx `reverted`, no connection call `no_log`. It covers
  swap, bridge, leverage and cancel from Solana too (all pass the relay payload as the mark): two real Solana swaps
  give `ok` with the data the hub ran, `other` with any other. Fixture `shared/__fixtures__/solana-sent.json`: a
  real borrow (message) and supply (deposit) with the call list recovered from the hub tx's calldata.
  Found on Docker: Solana now has v1 transactions, and asking with `maxSupportedTransactionVersion: 0` gets JSON-RPC
  error -32015, which read as `CHAIN_UNAVAILABLE` forever. The relay's verifier also reads with version 0, and the
  SDK builds v0 only, so -32015 is `no_log`. Docker: v0 and v1 non-SODAX transactions `INVALID_TX_HASH/no_log`; an
  invented signature `not_mined`, then `unseen` after 2 min; zero relay submits in the container log.
- Not done: 4 (message only), 5, 6, 7 as rated above. Stellar, Sui, NEAR and Injective signatures are still not read
  (an invented one waits 45 min). `sodax_mm_withdraw_prepare` from Ethereum fails `CHAIN_UNAVAILABLE` before and
  after: the SDK's public Ethereum RPC, which the README says to set in production.

### Review of the fixes (same day)

A whole-diff review (mine, an independent agent's, and a suite run with outbound sockets blocked, compared with
`9ce8de6`) found four things the fixes broke or left wrong; all fixed, 11,464 tests:

- **Cancel from Solana.** `takeCancel` branched on `family !== "EVM"` for "nothing is read of a cancel there": with
  Solana now read, a second named hash replaced a kept one already read `ok` and went to the relay unread. Now
  `readsSent(source)` (EVM, or an adapter with `readSent`); tests for Solana keep-on-ok and refuse-on-other, the
  unread-chain test moved to Stellar.
- **A unit test reached Solana mainnet.** `swapNonEvm.test.ts`'s Solana cancel read the real swap's signature live
  (its row has no `intent_hash`). The fixture now holds that swap (`solana-sent.json` `swap`), mocked there and
  checked in `sentTx` and the live contract test. Offline, only the 4 network tests HEAD already had fail.
- **Leverage withdraw order.** The hub wallet check sat in a `Promise.all` with the build: a fast build failure hid
  the refusal, and the API built a withdraw to a hub wallet first. Now read beside the price and awaited before the
  build; the test asserts no `/intents/withdraw` call.
- **Words.** `wrongTx` told a Solana user about an approve and `wallet_getCallsStatus`, EVM only now; stale
  "only EVM is read" comments in `follow.ts`, `intent/track.ts`, `moneyMarket/track.ts`. README: Solana joins the
  RPCs to set in production (public one limits per IP), and the long line rewrapped.

Held: bnUSD cap (live on a real supplier: one merged row, aToken `0xDBDc…`), `isHubWallet` (EOA and reverts
`false`, RPC failure `CHAIN_UNAVAILABLE`), Solana marks equal to the committed payload for swap, bridge, leverage and
cancel, no unhandled rejections, no import cycles. Weighed, kept: tracking from Solana now depends on a Solana RPC
(as EVM already does on its chain); an RPC without old history gives `unseen` for an old signature, past the 1 h
memo. CI runs `test:contract` (advisory on PRs), so the live Solana test runs there.

No `docs/kb/` in this repo.
