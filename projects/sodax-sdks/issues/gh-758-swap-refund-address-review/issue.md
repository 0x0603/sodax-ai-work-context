---
type: issue
repo: sodax-sdks
github: 758
status: Active
tags: [swap, refund-address, review]
updated: 2026-12-11
---

# Swap refund address review

- Source: https://github.com/gosodax/sodax-sdks/issues/758
- PR: https://github.com/gosodax/sodax-sdks/pull/759
- Review requested: latest local, unpushed changes in `sodax-sdks-wt-759`.

## Requirements reviewed

A market intent may refund to a source-chain address different from the depositor. The depositor retains ownership and approvals. Invalid refund addresses and limit-order refund overrides must fail validation. Readiness follows the refund recipient. Cancellation must work for the owner, and documentation promises anyone can reclaim after the deadline.

The backend Swaps API and leverage-hook refunds are non-goals. The implementation requires a deadline whenever the field is present, an acknowledged deviation from the approved plan's different-recipient-only rule.
