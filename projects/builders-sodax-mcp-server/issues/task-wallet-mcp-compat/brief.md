---
type: brief
repo: builders-sodax-mcp-server
github: 156
status: Active — research issue gosodax/sodax-mcp#156 (Feature, sub of #119, Sodax board Backlog, Builders MCP, assignee 0x0603). Body reframed as research and plan comment expanded 2026-11-30 (status table, wallet findings, proposed design, spike, build as later issues)
next: spike on a dev Privy app (app secret alone can't sign; signer + raw_sign on Sui/Stellar/NEAR; Sonic; Injective address; localhost challenge); Privy cost estimate; team agreement; build issues per repo after that. Plan comment rewritten short 2026-11-30 (option B, thin proxy, limits optional, SVG diagrams); details moved to research.md third pass. Research goal (user): support every SODAX network (14 chain families) — third-party adapters where they fit, the Privy adapter (raw_sign on secp256k1/ed25519) for the rest; Stacks, ICON, Zcash, Cardano are not Privy chain types, so they reuse a same-curve wallet (spike). SDK check (sodax-sdks 99608ca6): the SDK builds every network's txs and messages and calls `I<Chain>WalletProvider` (14 interfaces); the Privy adapter = those interfaces, forked from wallet-sdk-core private-key providers (none for Cardano). MPC-relay withdrawals (Monad EIP-191, Tron TIP-191, XRP raw ed25519, TON signData, Zcash signmessage, Cardano CIP-30 signData) need message signing and have no raw mode; Cardano signData looks blocked by raw_sign's 32-byte hash. Open: where the SDK runs (hosted raw vs inside the Wallet MCP). Connect page moves to the partner portal (user, 2026-11-30): Google login via Better Auth there + a Privy login for wallets; tie the agent to the org's API key; portal is on SDK v1 with no tests/CI
updated: 2026-11-30
tags: [mcp, wallet, agents, compatibility, walletconnect]
related_issues: [79, 119, 129, 130, 151]
---

# Wallet MCP compatibility · brief

## State

- Origin: team API/MCP call on 2026-11-30. Robi asked Sang to research how wallet providers expose wallets to
  agents and how the SODAX MCP's unsigned steps can flow into them without friction ("the bridge is the only thing we
  need to do; don't reinvent Privy"). David: be compatible with the big players *and* recommend an in-house agent
  wallet, which the Hana team is building (not released yet).
- Goal: SODAX never holds or builds a wallet. Providers solve the wallet (the bottleneck); SODAX is the bridge.
  A signing page and a local signer were proposed, then dropped: they are the friction the call named.
- Research done (`research.md`, second pass).
  - The trend is cloud agent wallets: Privy, Coinbase, OKX, Phantom, MetaMask.
  - Protocols plug in from outside, as Coinbase plugins and the Privy + Yield.xyz recipe.
  - Plan: provider-shaped output plus a hash-back path, and plugins/recipes for Privy and Coinbase first.
  - Gaps for Hana: Sonic 146 and send on Sui/Stellar/NEAR/Injective.
- The user then chose a design (`plan.md`): SODAX's Privy app with user-owned wallets, a local Wallet MCP, hosted
  fill and broadcast. #156 is a research issue: it ends in an agreed design and build issues, no code.
- This supersedes building our own Wallet MCP first: `../task-user-operated-wallet-mcp/` is parked.

## Where Privy runs (caveat on the broadcast plan)

- **Privy's official MCP (`privy-io/privy-mcp-server`, npm `@privy-io/mcp-server`, 2 stars, last push 2026-02-09)
  needs `PRIVY_APP_ID` + `PRIVY_APP_SECRET` in its env**, so it is a tool for an app owner, not for end users of
  SODAX's app. Dedicated tools only for Ethereum and Solana; other chains get `create_wallet` + `raw_sign`. (An earlier
  note here said "Privy has no MCP": wrong.) Its agent CLI (`@privy-io/agent-wallet-cli`) holds only Ethereum and
  Solana wallets.
- **Raw sign lives only in a Privy app's REST API**, which needs an app id and secret. So the non-EVM path works for
  a partner backend that owns a Privy app.
- **It does not work for an end user in Claude.** They would need SODAX's own Privy app (the sodax.com email wallets,
  decision 0003) plus Privy agent authorization.
  - SODAX would own the app and ship the client tool. That is a custody-adjacent call for Robi and David.
  - Raw sign on the agent OAuth endpoint is undocumented.

## Other asks from the same call

- Token efficiency of the MCP matters for marketing; watch the MCP proposal to serve skills from an MCP server.
- Stellar: agents should surface wallet readiness (trustline, funding) on every network we support.
- Timeline given to marketing: weeks, not months; hold the MCP campaign about 2-3 weeks until signing is smooth.
- Later: list the MCP in the Claude / ChatGPT / Grok connector directories.

## File map

| Question | File |
| --- | --- |
| Which wallets, which shapes, which chains, what to build | `research.md` |
| Design: SODAX Privy app, local signer, MCP fill/broadcast, per-chain signing | `plan.md` |
