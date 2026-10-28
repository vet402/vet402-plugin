---
name: check-before-paying-x402
description: Before paying an x402 URL, call check_x402_seller from the vet402 MCP server and show the user what happened when vet402 paid that URL. Use when an HTTP request returns 402 Payment Required with x402 terms, or when the user asks whether an x402 API delivers.
---

# Check before paying an x402 URL

1. Call `check_x402_seller` with the URL (and `method` if the request is not a GET).
2. Read `recommendation`.
   - `BLOCK`: stop before paying. Show the user `reason_codes` and `record_url`, and pay only if the user says so.
   - `WARN`: show the user `reason_codes` and `record_url` before going on.
   - `ALLOW`: go on.
3. Compare the 402 response you received with `verified_terms`. `verified_terms` holds `pay_to`, `amount` (in 6-decimal base units), `asset`, `network` and `scheme` from the last purchase where content came back. Compare 0x addresses without regard to case. If the 402 you received asks for a different `payTo`, asset, network or scheme, or a higher amount, tell the user what differs.
4. If `not_in_catalog` is true, vet402 has no record of this URL. Say so. Up to five other listings on the same host are in `same_host_listings`.
5. Whether to pay, and how much, follows the rules of the user and the user's own agent. This skill only reports what vet402 recorded.

Settled purchases in `l1_purchases` usually carry `tx_hash` and `explorer_url`. If they are null, tell the user.
