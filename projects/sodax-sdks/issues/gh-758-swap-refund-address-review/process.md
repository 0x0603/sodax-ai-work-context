---
type: process
repo: sodax-sdks
github: 758
updated: 2026-12-11
---

# Review evidence

## 2026-12-11

### Cancellation

`resolveCancelSrcAddress` permits a non-owner once hub time passes the deadline. `buildCancelRelayData` still targets `intent.creator`. Non-hub `SpokeService.sendMessage` simulates and sends the supplied identity to that wallet. A read-only Sonic `eth_call` using an existing deployed wallet from the checked-in relay E2E fixture and an empty call array passed for the owner's source address and failed for a different address with `Mismatched address and caller`. This proves wallet authorization happens before the cancel payload and does not become permissionless when the intent expires. The pre-existing non-EVM harness independently fails its destination-wallet expectation. Route through the canceller's authorized wallet and keep Solana/Bitcoin relay metadata consistent.

### Zero identities

`isValidRefundAddress` checks the complete encoded recipient against an all-zero regex. Existing `SwapService.refundNonEvm.test.ts` reports four accepted identities: ICON zero contract, Stellar zero account key, Stacks zero principal hash, and TON zero public key. Serialization tags or the TON StateInit hash make the encoded recipient nonzero. The guard must validate the underlying per-family identity rather than the release encoding. No transactions were sent.

### Readiness cache

A temporary diagnostic test copied the established `useSwapAllowance` mock pattern and asserted that changing only `refundAddress` changes `queryKey`. It failed: keys are equal. `refetchInterval` stops when readiness is true, so a new recipient can inherit the previous recipient's ready state. The temporary test was deleted after the run; output remains in `/tmp/sodax-759-cache-proof.log` for this machine only.

### Same recipient

A Node diagnostic against the built SDK mocked only the Stellar Horizon account response: an authorized USDC trustline with balance equal to limit (100 units). With the same sender, amount (10 units), and route, `isAllowanceValid` returned `{ ok: true, value: true }` without an override and `{ ok: true, value: false }` with `refundAddress: srcAddress`. The deposit frees the room needed for its own refund, so a same-recipient override should use zero extra room, as the default does.

### Checks

- SDK suite excluding the live untracked harness: 1,702 passed, 2 failed; both failures are in the existing untracked non-EVM harness. All 111 other test files passed.
- dapp-kit: 1,083 passed across 55 files.
- SDK E2E: 18 passed across 5 files.
- Root `pnpm checkTs`: final run 16/16 passed. First run saw missing Privy declarations while a concurrent build was regenerating them.
- Read-only `biome lint packages/sdk packages/dapp-kit`: exit 0, 27 warnings and 1 info, no fixes applied.
- `pnpm check:ai`: 9/9 tasks passed.
- AI dev files, doc links, generated docs pages: passed.
- Did not execute the pre-existing live raw-build harness; its XRPL case registers a memo with the MPC relay. Mainnet cancellation proof used `eth_call` only.

### Workspace observations

Detached HEAD remained at `3c51be93`. `apps/demo/src/components/swaps/SwapCard.tsx` gained an uncommitted refund input during the review; it was inspected and preserved. Both original untracked test harnesses were preserved. GitHub connector credentials failed; `gh` read-only access retrieved the issue and PR. Contract repository access returned 404.
