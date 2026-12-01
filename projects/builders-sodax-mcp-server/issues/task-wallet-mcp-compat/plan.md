---
type: plan
repo: builders-sodax-mcp-server
status: Superseded in parts by the #156 plan comment (2026-11-30) — option B with a thin proxy, limits optional, Sui policy can't allow MoveCall, the Wallet MCP attaches signatures, localhost challenge before Approve. No code
updated: 2026-11-30
tags: [mcp, wallet, privy, agents, broadcast, signing]
related_issues: [151, 125, 129, 147]
---

# Agent wallets through SODAX's Privy app · design

Tags:
- [V]: read in docs, the Privy OpenAPI spec (`auth.privy.io/api/v1/openapi.json`, fetched 2026-11-30), or code.
- [D]: derived.
- [J]: judgement.
- [U]: unverified.

Code refs:
- MCP: `origin/development` `a36489d`.
- SDK: sodax-sdks `origin/main` `d422aa8d`.

## Goal and rules

An end user's agent swaps from any SODAX source chain without installing a wallet or handling a key. The user
approves once, within limits.

1. **Wallets are user-owned Privy embedded wallets on SODAX's Privy app.**
   - The keys sit in Privy's TEE as two shards [V].
   - The wallets are created on the client, in the user's session. They are never developer-owned.
2. **SODAX's servers never hold:**
   - a user key share;
   - the agent's signing credential;
   - a user JWT. With a user JWT and the app secret, `/v1/wallets/authenticate` mints a session key [V], so a
     server that saw both could sign.
3. **The agent's credential lives on the user's machine,** in a small local tool next to the agent.
4. **The hosted SODAX MCP still never signs.**
   - It prepares, fills, checks, broadcasts and tracks.
   - Broadcasting is new, and ADR 0001 D1 forbids it today [V], so D1 needs an amendment.

## Pieces

| Piece | Runs where | Holds | Job |
| --- | --- | --- | --- |
| SODAX Privy app | Privy | app id; app secret only in option B | already chosen for sodax.com email login (decision 0003) |
| Connect page `sodax.com/agent` | user's browser | user's Privy session | log in by email, create missing wallets, approve the agent with limits |
| `sodax-signer` (new, local stdio MCP) | user's machine | agent credential in the OS keychain | `connect`, `accounts`, `sign(signRequest)`: checks the request, then calls Privy |
| SODAX MCP (hosted) | SODAX | quote store | `prepare` (exists), **`fill`** (new), **`broadcast`** (new), `submit_and_track` (exists) |

## Flow

```text
One time:   signer.connect → link + code → user logs in at sodax.com/agent (email)
            → wallets created: ethereum, solana, sui, stellar, near → user approves limits

Each swap:  signer.accounts                      → addresses per chain
            sodax.prepare(fromAddress)           → quoteId, steps          (exists)
            sodax.fill(quoteId, step)            → signRequest              (new)
            signer.sign(signRequest)             → signature | signed tx    (Privy, no user click)
            sodax.broadcast(quoteId, step, sig)  → tx hash                  (new)
            repeat fill/sign/broadcast for the next step (approve → deposit)
            sodax.submit_and_track(txHash)                                  (exists)
```

## Per family: what is filled, what Privy signs, how SODAX assembles

| Family | `fill` adds | Privy call | SODAX assembles and sends |
| --- | --- | --- | --- |
| EVM (Sonic included) | nonce, gas, fees, chainId (raw tx has none: `types/src/evm/evm.ts:10-15`) | `eth_signTransaction` on the ethereum wallet → `data.signed_transaction` (RLP) [V] | decode, compare, `eth_sendRawTransaction` on the server's RPC, so Sonic doesn't depend on Privy's chain list [D] |
| Solana | fresh blockhash (valid 60–90 s) | `signTransaction` (base64) on the solana wallet [V] | `sendRawTransaction` |
| Sui | sender, gas price/budget/coins: build to BCS (`tx.build`; today the MCP hands out unbuilt JSON) | `raw_sign {bytes: intent‖txBytes, encoding: hex, hash_function: blake2b256}` [V, enum in spec] | `0x00‖sig‖pubkey` → `executeTransaction`. Needs the wallet's public key [U: field name] |
| Stellar | nothing; the SDK envelope is complete (`StellarSpokeService.ts:278-370`) | `raw_sign {hash: sha256(signature base)}` [V] | `addSignature` (pubkey from the G-address) → Soroban `sendTransaction` |
| NEAR | build tx: implicit-account pubkey, access-key nonce, recent block hash (the SDK fuses this today) | `raw_sign {hash: sha256(borsh tx)}` [V] | `SignedTransaction` → `sendTransactionUntil` |
| Injective | account number, sequence, fee, pubkey | `raw_sign {hash: keccak256(SignDoc)}` on the **ethereum** wallet; same key, `inj1` = bech32 of the EVM address (`accounts-B_bymcv_.js:170-173`) [V] | `TxRaw{signatures: [r‖s]}` → broadcast; pubkey recovered from the signature |

Bitcoin, ICON and Stacks are not MCP swap sources today, so they are out of scope.

## The one open question that picks the build: option A or B

Privy offers two ways for a local agent to act on a user-owned wallet. The docs leave the deciding facts open.

**A. Agent authorization (device code).**
- The user approves at our page (`device_verify`) [V].
- The agent gets:
  - a 15 min access token;
  - a 30 day rotating refresh token;
  - an HPKE-delivered authorization key [V].
- It calls `auth.privy.io/api/oauth/v2/wallets/{id}/rpc` with no app secret [V].
- **Unknowns:**
  - whether that endpoint takes `raw_sign`, `eth_signTransaction` and Solana `signTransaction`. Only
    `eth_sendTransaction` and `personal_sign` are shown, and the endpoint isn't in the OpenAPI file;
  - whether a policy can attach to the grant [U].
- **If both work:** no relay and no app secret on our side. Simplest.

**B. Signer key with a SODAX relay (fully documented).**
- **Setup:** `sodax-signer` makes a P-256 key in the keychain. Our page registers it as a key quorum and adds it as
  a signer with a policy on each wallet. The owner's signature is required, given in the user's session [V].
- **Sign:** `sodax-signer` signs each Privy request with that key (`privy-authorization-signature`).
- **Relay:** `api.privy.io` needs the app secret on every call (`appSecretAuth` on `raw_sign` and `rpc`) [V], so
  SODAX relays. The relay adds the secret and forwards only requests whose payload matches a `signRequest` it
  issued for that API key.
- **Custody:** the relay can't forge or alter a request, because the signature covers the body [D]. It never sees a
  user JWT.

**Spike first:** a dev Privy app on testnets settles A or B in a day.

## Limits

| Family | Privy policy | Checked by |
| --- | --- | --- |
| EVM | `eth_signTransaction` rules on `chain_id`, `to` = SODAX contracts and approve spender; rolling-window caps exist only for `eth_signTransaction` [V] | Privy (TEE) |
| Solana | program-instruction allowlist [V] | Privy |
| Sui | `signTransactionBytes`, Move-call rules [V] | Privy |
| Stellar, NEAR, Injective | none: the policy `chain_type` enum is ethereum/solana/tron/sui/xrpl [V] | `sodax-signer` decodes and checks; the relay in B checks the digest |

Limits:
- **One policy per wallet, one override per signer** [V].
- **For chains with no Privy policy**, a compromised machine could sign anything. Offer a per-chain off switch,
  and say so in the connect page [J].

## Changes in the MCP

- **ADR 0001 D1:** "never signs" stays; "never broadcasts" goes. Reword "never signs or moves funds" in tool texts
  (`swap.ts:143,187,200`, `server.ts:55`).
- **New tools `fill` and `broadcast`.** They share swap and bridge, and match #151's acceptance criteria:
  - only the API key that prepared;
  - a signed tx must decode to the filled step;
  - the hash is computed from the bytes and returned on RPC timeout;
  - re-sending is safe;
  - no new nonce while a signed tx may be pending.
- **Quote store keeps the filled step's digest and state.** It keeps no steps today (`quoteCache.ts:16-39`). Memory
  only loses them on restart, so this needs Redis first (#125).
- **Broadcast clients per family:**
  - EVM, Solana, NEAR and Stellar clients exist for reads (`sodax.ts:298-366`, `solana.ts:100`, `near.ts:92`,
    `stellar.ts:132`).
  - Sui goes through the SDK's private gRPC client.
  - Injective is REST only, with fixed endpoints.
  - Nothing sends today [V].
- **`signRequest` and signed blobs need their own secret-screen rule.** The exemption is by field name
  (`secrets.ts:62-70`).

## Changes in the SDK

- **Injective:** let the raw path take a pubkey. It throws for an account with none on chain
  (`InjectiveSpokeService.ts:241-246`).
- **NEAR:** a two-phase build (unsigned tx → bytes), separate from send.
- **Sui:** build to bytes with the sender set (the browser path already does it).

## UX limits [J]

- **Needs a client that runs a local MCP:** Claude Code, Claude Desktop, Cursor. claude.ai web and ChatGPT
  connectors are remote only. Not in v1.
- **The user funds their Privy addresses.** Showing addresses and an on-ramp link fits the connect page.
- **Cost on SODAX:** Privy MAU tiers plus $0.01 per signature past 50K a month [V]. An approve and a deposit are
  two signatures.

## Phases

0. **Spike:** A vs B. Device-grant methods, a policy on the grant, `eip155:146` signing, the Sui public key,
   Injective on the ethereum wallet.
1. **Paperwork:** ADR 0001 amendment and the #151 body; Robi reviews.
2. **MCP:** `fill`/`broadcast` for EVM (Sonic included) and Solana, on Redis (#125).
3. **Client side:** `sodax-signer` and the `sodax.com/agent` connect page (EVM and Solana).
4. **More families:** Stellar and NEAR, then Sui, then Injective (with the SDK patches).
5. **Hardening:**
   - limits;
   - docs;
   - a small mainnet run per family, which needs funded wallets and the user's go.

## Relation to earlier work

- **`../task-user-operated-wallet-mcp/`** (parked) had the same split: a local wallet tool signs, SODAX verifies and
  broadcasts. It assumed the user's own Privy app. This design swaps in SODAX's app, user-owned wallets and
  agent approval; its durable-retry and approval-binding sections still apply.
- **#151** is the generic MCP half. It serves any signer, not only Privy.
