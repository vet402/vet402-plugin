---
name: fix-my-x402-endpoint
description: When working on your own x402 endpoint, call check_my_x402_endpoint from the vet402 MCP server to see which catalogs list it, what happened when vet402 paid it, and what to fix first. Use when building, debugging or listing an x402 seller.
---

# Fix my x402 endpoint

1. Call `check_my_x402_endpoint` with any URL on your host.
2. Look at `listed_in`. If it is empty, vet402 did not find the endpoint in the catalogs it reads (`listing_sources` in the answer names them).
3. Look at `l0`. It counts the listings by what happened when vet402 asked without paying: `pass` (a valid 402), `fail`, `unverified` and `not_probed`. If `l0` is null, vet402 has no L0 counts for this host.
4. Look at `l1` and `l1_failure_modes`. `l1` shows how many times vet402 paid and how many times content came back. `l1_failure_modes` lists how the other purchases failed.
5. Each failure mode has its own `fix_first_url`. Start with the mode that has the highest `count`, then check `listings[].next_purchase_earliest_at` to see when vet402 can buy again.
