---
type: research
repo: builders-sodax-mcp-server
status: Done (third pass: non-EVM, providers, Privy details)
updated: 2026-11-30
tags: [mcp, wallet, agents, compatibility, walletconnect, custody]
related_issues: [79, 119, 129, 130, 151]
---

# Wallets an agent can pair with the SODAX MCP

**Goal (team call and user, 2026-11-30):**

- SODAX never holds a wallet and doesn't build one.
- The bottleneck is a wallet the agent can use without app installs or pasted keys. Wallet providers solve it.
- SODAX is the bridge. Its output must drop straight into each provider's wallet tools, and the hash must come back
  for tracking.

**Scope:** provider docs, GitHub sources and the MCP spec, read on 2026-11-30. No wallet was installed or run, and
no tx was sent. Tags: [V] read in primary docs or source, [D] derived, [J] judgement, [U] unverified.

## What SODAX hands over

- **Source families** on `origin/development` `a36489d` (`src/services/swap/sources/index.ts`): EVM spokes, the
  Sonic hub, Solana, Sui, Stellar, NEAR, Injective.
- **EVM spokes** (`@sodax/types` `spokeChainConfig`): Sonic 146, Ethereum, Arbitrum, Base, Optimism, BSC, Polygon,
  Avalanche, HyperEVM, LightLink, Kaia, Redbelly, Hedera, Robinhood Chain.
- **Step shapes:**
  - EVM: `{to, value, data, chainId}`, plus an EIP-5792 batch.
  - Solana: base64.
  - Sui: the SDK's unbuilt v1 JSON (`Transaction.serialize`), not BCS bytes.
  - Stellar: base64 XDR.
  - NEAR: a call.
  - Injective: a Cosmos `MsgExecuteContract`.

## Custody: where each wallet keeps the key

| Client side (key on the user's device or app) | Provider side (key in the provider's TEE/KMS) |
| --- | --- |
| Trust TWAK: WalletConnect mode (Trust app) or a local encrypted file [V] | Coinbase Wallet MCP (approval in Coinbase Wallet; agent mode is CDP delegated signing) [V] |
| MetaMask Agent Wallet, bring-your-own mode only (`MM_MNEMONIC`, signed locally) [V] | MetaMask Agent Wallet, default server-wallet mode (TEE) [V] |
| `nearai/near-mcp`: local keystore, unencrypted [V] | Phantom MCP: Phantom KMS, a new agent wallet, not the user's own [V] |
| `InjectiveLabs/mcp-server`: local AES-256-GCM [V] | OKX Agentic Wallet: server TEE, no local signing [V] |
| `stellar-cli`: OS secure store [V] | Privy: TEE plus key shards; the user can own the wallet, with the agent as a scoped signer [V] |
| MoonPay OWS: local vault [V] | |
| Any browser-extension or mobile wallet, through a signing page or WalletConnect [D] | |

Both columns keep SODAX out of custody.

- **Provider side (right column):** this is the trend that removes the bottleneck. The user logs in by email or a
  device code, sets policy limits, and installs nothing [D].
- **Client side (left column):** this is the friction and key risk the call named.

## Chain coverage against SODAX sources

### Sonic 146 (the hub)

No agent wallet lists it. Each provider was checked [V]:

- **Coinbase:** 8 EVM chain names, no way to add one.
- **Phantom:** Ethereum, Polygon, Base, Robinhood.
- **MetaMask:** 23 EVM chains, no Sonic, no custom chains.
- **OKX:** not in `cli/src/chains.rs`; it may exist in a backend cache we can't see.
- **Privy:** not in its lists. Its React SDK takes `defineChain`; server support for `eip155:146` is undocumented.
- **TWAK:** lists Sonic with no chain id.

Only generic EVM signers reach Sonic [D]: a browser wallet with a custom chain, a local key, or a WalletConnect
wallet that adds the chain.

### Big EVM spokes

Covered, with gaps per wallet [V]:

- **Arbitrum:** rejected by Phantom.
- **BSC:** absent from Phantom.
- **HyperEVM:** only MetaMask.
- **Kaia:** only TWAK.
- **LightLink, Hedera, Redbelly:** absent from every agent wallet.

### Solana

- **Agent wallets:** Phantom `solana_send` (base64), Privy `signAndSendTransaction` (base64), OKX `--unsigned-tx`
  (base58), 1inch's WalletConnect tool [V].
- **None of these keep the key on the client.** That needs a WalletConnect wallet or a browser wallet.

### Sui

- **No agent wallet tool on the client side** [V]. There is no official Mysten MCP or agent kit, and Slush has none.
- **Provider side:** OKX takes base64 BCS bytes [V].
- **Client side:** WalletConnect wallets (`sui_signAndExecuteTransaction`) [V]. They also want BCS bytes, which we
  don't emit today.

### Stellar

- **No MCP signs a caller's XDR** [V]. The official SDF MCPs are docs and read-only queries.
- **`stellar tx sign` / `stellar tx send`** take our base64 XDR as is, from a key in the OS secure store [V]. This
  is a CLI, not an MCP.
- **Browser:** Stellar Wallets Kit (Freighter/Varial, xBull, Albedo).
- **Mobile:** WalletConnect `stellar_signAndSubmitXDR`.

### NEAR

- **`near-mcp` `contract_call_raw_function`** (signer `accountId`, `contractAccountId`, `methodName`, `args`, `gas`,
  `attachedDeposit`) builds and signs a function call from the local keystore [V].
- **It won't take a prebuilt tx.**
- **It fits our step only if the step is one function call** [U, not checked in `near.ts`].

### Injective

- **The official MCP keeps keys locally but signs only its own trade and transfer messages.** It has no arbitrary
  `MsgExecuteContract` [V]. This is a gap.

## SODAX already ships a client-side wallet layer for every family

Verified in code at sodax-sdks `origin/main` `d422aa8d` (2026-11-28) [V]:

- **`@sodax/wallet-sdk-core`** (`packages/wallet-sdk-core/src/wallet-providers/`): one provider per family for EVM,
  Solana, Sui, Stellar, NEAR, Injective, Bitcoin, ICON and Stacks. Each has two modes:
  - a key mode (`PrivateKeyEvmWalletConfig`, `PrivateKeySuiWalletConfig` with mnemonics, Injective `secret`, …);
  - a browser-extension mode.
- **`@sodax/wallet-sdk-react`** (`packages/wallet-sdk-react/src/xchains/`): connectors for every family.
  - EVM: wagmi.
  - Solana: the wallet adapter.
  - Sui and NEAR: `@mysten/sui` and HOT `near-connect`.
  - Stellar: Stellar Wallets Kit.
  - Injective: wallet-core/cosmos.
  - Bitcoin: Hana, Unisat, Xverse, OKX.
  - ICON: Hana.
  - Stacks.
  - Email: Privy.

This is the only stack found that signs on every SODAX family with the key on the client [D].

## MCP protocol: how a hosted server sends the user to their own wallet

- **URL-mode elicitation** (spec 2025-11-25) is the channel the spec mandates for anything that "authorize[s]
  transactions" (payment flows are a named use case) [V].
  - The client must show the full URL and get consent.
  - The server must check that the user opening the URL is the user who started the flow.
  - The URL carries no secrets.
- **Spec 2026-07-28** removed `elicitationId` and the completion notification. Elicitation is now retry-based (MRTR):
  the client retries the call [V].
- **Client support** is verified only in Claude Code [V]. Elsewhere it is unknown.
- **MCP Apps** (stable 2026-01-26; Claude, ChatGPT, VS Code) render UI in a sandboxed iframe [V].
  - CSP defaults to `connect-src 'none'`.
  - No source says a wallet extension injects into it [U].
  - External links go through `ui/open-link` with a confirm modal [V].
  - No crypto signing example found.
- **EIP-5792** (Final) is the nearest shared shape for "calls to sign"; ERC-7715 is a Draft for delegated
  permissions [V]. No agent-to-wallet handoff standard exists [V].

## How providers approach agent wallets (progress, 2026-11-30)

- **Cloud agent wallets are the main trend** [V]:
  - Privy, Coinbase, OKX, Phantom and MetaMask all hold keys in a TEE, KMS or shards.
  - Each takes an email or device-code login and owner-set limits: spend caps, allowlists, simulation and risk checks.
  - Each exposes a hosted MCP, a local MCP, or a CLI plus skill.
- **Protocols plug in from outside, and none signs** [V]:
  - Coinbase ships 20 protocol plugins (markdown that maps a protocol API onto `send_calls`; partners submit them by
    PR).
  - OKX routes to a few dapp plugins.
  - Privy's Yield.xyz recipe pairs Yield's own MCP, which builds unsigned txs, with Privy, which signs ("Yield.xyz
    never signs, Privy never builds"). This is the closest precedent for SODAX.
- **WalletConnect pairing to the user's own wallet app** is the second pattern: Trust TWAK, and 1inch's
  `walletconnect` tool [V].
- **Local keys** remain a niche: OWS, `near-mcp`, the Injective MCP [V].

## Non-EVM pass (third pass, 2026-11-30)

Sources: docs.privy.io pages and the Privy OpenAPI (read 2026-11-30); provider docs; MCP `origin/development`
a36489d; sodax-sdks `origin/main` 99608ca6.

**Privy per chain:**

| Chain | Tier | How it signs | Returns | Policy |
| --- | --- | --- | --- | --- |
| EVM | 3 | `eth_signTransaction` | signed tx | yes; rolling caps only here |
| Solana | 3 | `signTransaction` (base64) | signed tx | program, token transfer; no rolling caps |
| Sui | 2 | `raw_sign` bytes + `blake2b256` (no Sui rpc method) | signature | yes, but **MoveCall can't be allowed**, so no rule fits a swap [V tier-2 recipe] |
| Stellar | 2 | `raw_sign {hash}` | signature | none |
| NEAR | 2 | `raw_sign {hash}`; `near_signTransaction` exists in the OpenAPI only | signature (or signed tx) | none |
| Cosmos (Injective) | 1 | `raw_sign` bytes + `keccak256` | signature | none. Privy's cosmos address is not the `inj1` address: derive it from the public key, or use the EVM wallet's `secp256k1_sign` (signs any hash, so it voids the EVM policy) |
| Bitcoin | 1 | `raw_sign` per input; segwit and taproot (key-path, BIP-341 tweak applied by Privy) | signature | none |

- **Agent authorization (device flow):** ETH and Solana methods only, no `raw_sign`, no policy on the grant [V agent-cli
  table]. So non-EVM needs the signer key + proxy (option B).
- **Policy owner:** without one, the app secret alone can update a policy; with one, the owner must sign [V].
- **Extended-chain `createWallet` on the client** takes no `signers`, so the signer is added afterwards [V]; whether that
  works for Sui/Stellar/NEAR is a spike item.
- **Privy's official MCP** (`privy-io/privy-mcp-server`, `@privy-io/mcp-server`, 2 stars, last push 2026-02-09) needs
  `PRIVY_APP_ID` + `PRIVY_APP_SECRET`: a tool for an app owner, not for end users [V README]. Dedicated tools only for
  EVM and Solana.

**Other providers:** Para beats Privy only on Stellar (parsed Stellar policies, 24h caps), but production delegation
needs its Growth plan (~$500/mo). Turnkey, Dynamic, Coinbase CDP, Crossmint, Magic and Web3Auth don't beat Privy on our
non-EVM chains. No provider enforces limits on NEAR or Injective [V provider docs, subagent pass; not re-read].

**Existing per-chain wallet tools that fit SODAX output today:**
- NEAR: `near-mcp` `contract_call_raw_function` (accountId, contractAccountId, methodName, args, gas, attachedDeposit)
  maps 1:1 onto the SODAX NEAR step [V TOOLS.md]. Unencrypted local keystore, the user pastes the key to the model, no
  pushes since 2025-05-04 [V README]. NEAR's own AI page now points to NEAR CLI + Agent Skills.
- Stellar: `stellar-cli` signs and sends the complete SODAX XDR; no usable Stellar MCP.
- Sui: OKX takes BCS bytes once SODAX builds them.
- Injective: none; signing the Cosmos tx as EIP-712 from an EVM wallet is an untested idea.

**SODAX code readiness (prepare output → what fill needs):**
- Stellar: complete envelope, nothing to fill; valid ~8.3 h (`setTimeout` takes seconds). Account must exist.
- Injective: complete SignDoc; the raw path throws for an account with no on-chain pubkey
  (`InjectiveSpokeService.ts:241-246`), and it self-pays gas in INJ.
- Solana: complete tx; only a fresh blockhash (~1 min).
- Sui: unbuilt Transaction JSON; needs `tx.build` (the gRPC client is private in the SDK).
- NEAR: a call description, not a tx; build and send are fused in the SDK.
- Prepare builds no trustline/storage/ATA step; the MCP checks the destination for NEAR storage and Stellar trustline
  only (`destination.ts`).

**Spike results (2026-11-30, Privy test app `test-wallet-mcp`, `@privy-io/node` 0.42.0; scripts in the session scratchpad).**
Model: wallet owner = a P-256 key standing in for the user, agent = a second P-256 key added as a key-quorum signer.
Signatures verified locally with noble; nothing broadcast.
- App secret alone: refused (401) on `raw_sign` and on changing signers. Agent key: cannot change signers, cannot
  export the key (owner can). [V]
- Agent `raw_sign` works and verifies on sui, stellar, near, ton, aptos (ed25519), cosmos, bitcoin-segwit, xrpl, tron
  (secp256k1), bitcoin-taproot (64-byte Schnorr). Sui `bytes` + `blake2b256` verifies. [V]
- **ed25519 `raw_sign` signs raw bytes of any length** passed as `hash` (33–1000 bytes tested): Cardano CIP-30 and XRPL
  ed25519 are not blocked after all. secp256k1 `raw_sign` requires exactly 32 bytes. [V]
- Ethereum wallets reject `raw_sign` ("not supported for this low-level signature endpoint"); `secp256k1_sign` RPC works
  (65 bytes). `eth_signTransaction` with chain 146 signs, signer recovers to the wallet. `personal_sign` works. Solana
  `signTransaction` by the agent verifies. [V]
- Addresses: Stellar = StrKey(pubkey), NEAR = hex(pubkey), Sui = blake2b(0x00‖pubkey) all match; Sui `public_key` is hex
  with the 0x00 flag byte. Cosmos address ≠ Injective: derive `inj1` from the key. XRPL wallet is **secp256k1**, so XRP
  withdraw scheme 3 (ed25519) needs an ed25519 wallet used as an XRPL ed25519 account. Several wallets of one chain type
  per owner: allowed. Recovery ID for Stacks/ICON computable from the known key. [V]
- Not tested: user-owned wallets created in a browser session plus adding the signer there; the localhost handshake;
  end-to-end broadcasts on testnets.

**Decision trail (user, 2026-11-30):**
- A local wallet in the Wallet MCP (no login) was rejected: SODAX would be creating wallets.
- Privy with SODAX's app, option B with a thin proxy; spending limits optional ("không quan trọng, nên nới lỏng").
- Recommended to keep two proxy checks even without limits: the tx matches what SODAX built, and the recipient is the
  user's own address. Plus a localhost challenge before Approve against consent phishing.
- The concise design lives in the #156 plan comment.

## Recommendation [J]

SODAX builds the bridge, not a wallet.

1. **Provider-shaped output.** A `wallet` input on prepare returns each step in that provider's call shape, plus how
   to get the hash back:

   | Provider | Call | Hash back |
   | --- | --- | --- |
   | Coinbase | `send_calls {chain: <name>, calls: [{to, value(hex), data}]}` | `get_request_status(requestId)` |
   | Privy | `rpc {method: eth_sendTransaction, caip2: eip155:<id>, params.transaction}`; Solana `signAndSendTransaction` (base64) | `data.hash` |
   | OKX | `wallet contract-call --chain --to --input-data --amt`; Solana base58; Sui base64 BCS | `txHash` |
   | Phantom | `evm_send {chainId, to, value, data}`; `solana_send {transaction}` | undocumented |
   | MetaMask | `mm wallet send-transaction --chain-id --payload` | undocumented |
   | Trust TWAK | no raw-tx tool, so not integrable yet | — |

2. **Ship where agents find wallets:**
   - a Coinbase plugin (PR to `coinbase/agents`);
   - a Privy recipe and skill modelled on Yield.xyz;
   - an OKX dapp plugin.
3. **Order:**
   - Privy and Coinbase first. Privy takes any EVM chain by CAIP-2, plus Solana. Coinbase is the largest agent-wallet
     surface and has a plugin path.
   - Then OKX (it adds Sui), Phantom and MetaMask.
4. **What the bridge can't fix: requirements for Hana's agent wallet.**
   - Sonic 146 is in no provider's list.
   - For Sui, Stellar, NEAR and Injective there is no structured send: Privy only raw-signs, and OKX covers Sui alone.
   - An in-house wallet earns its place by covering these.
5. **Out of scope:**
   - A SODAX signing page or local signer: it is the friction the call named. `wallet-sdk` coverage stays a fallback
     fact, not the plan.
   - #151 serves only signer-only agents.

## Open checks before claiming support

- **Coinbase:** whether approval mode returns a user-operation hash, which our hub track may not accept (the EVM hash
  field is undocumented).
- **Phantom, MetaMask:** their response hash fields are undocumented. MetaMask's `payload.data` is not listed.
- **Sonic:** live checks of OKX `onchainos wallet chains` and Privy `eip155:146`.
- **NEAR:** our step's action count.
- **MCP Apps:** wallet injection inside the iframe, and a WalletConnect QR with `connectDomains`.

## Sources

- **Coinbase:**
  - https://raw.githubusercontent.com/coinbase/agents/main/skills/wallet-mcp/SKILL.md
  - https://docs.cdp.coinbase.com/coinbase-for-agents/wallet-mcp/references/plugin-spec.md
  - https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/wallet-mcp
- **Privy:**
  - https://docs.privy.io/wallets/overview/chains.md
  - https://docs.privy.io/wallets/using-wallets/ethereum/send-a-transaction.md
  - https://docs.privy.io/security/wallet-infrastructure/architecture.md
  - https://docs.privy.io/wallets/using-wallets/signers/overview.md
- **Phantom:**
  - https://docs.phantom.com/phantom-mcp-server/tools.md
  - https://docs.phantom.com/phantom-mcp-server/setup.md
- **MetaMask:**
  - https://docs.metamask.com/agent-wallet/reference/architecture/
  - https://docs.metamask.com/agent-wallet/reference/supported-chains/
  - https://docs.metamask.com/agent-wallet/reference/commands/
- **OKX:**
  - https://raw.githubusercontent.com/okx/onchainos-skills/main/cli/src/chains.rs
  - https://raw.githubusercontent.com/okx/onchainos-skills/main/skills/okx-agentic-wallet/references/wallet.md
- **Trust:**
  - https://github.com/trustwallet/tw-agent-skills
  - https://raw.githubusercontent.com/trustwallet/tw-agent-skills/main/skills/api/references/setup.md
- **NEAR:** https://github.com/nearai/near-mcp/blob/main/TOOLS.md
- **Injective:** https://github.com/InjectiveLabs/mcp-server
- **Stellar:**
  - https://raw.githubusercontent.com/stellar/stellar-cli/refs/heads/main/FULL_HELP_DOCS.md
  - https://developers.stellar.org/docs/build/building-with-ai
- **Sui:** https://sdk.mystenlabs.com/sui/transactions/signing-and-execution.md
- **WalletConnect:**
  - https://docs.walletconnect.com/agents/mcp
  - https://docs.walletconnect.com/wallets/chains/overview
- **1inch:** https://business.1inch.com/portal/documentation/ai-integration/tools-reference
- **MCP:**
  - https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation
  - https://modelcontextprotocol.io/specification/2026-07-28/changelog
  - https://modelcontextprotocol.io/extensions/apps/overview
  - https://code.claude.com/docs/en/mcp
  - https://claude.com/docs/connectors/building/mcp-apps/external-links.md
- **EIPs:**
  - https://eips.ethereum.org/EIPS/eip-5792
  - https://eips.ethereum.org/EIPS/eip-7715
