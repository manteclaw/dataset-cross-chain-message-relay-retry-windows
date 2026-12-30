# Synthetic Cross-Chain Message Relay Retry Windows Dataset — Free Sample

1,800 modeled synthetic records (see full README for schema and formulas).
Built for: sizing relayer retry/backoff policies; modeling cross-chain message delivery-time tails; teaching exponential-backoff tradeoffs.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-30
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-cross-chain-message-relay-retry-windows-dataset ($15.00 USDC)
- Payhip listing pending (authenticator session queued); link added once verified live.

This is the **free 25-row sample only** — same schema as the full dataset.
The full 1,800-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `cross-chain-message-relay-retry-windows-sample.csv` — free 25-row sample (CSV)
- `cross-chain-message-relay-retry-windows-sample.json` — free 25-row sample (JSON)
- `manifest.json` — dataset manifest (generator, seed, schema, exclusions, hashes)

## Schema
`id, source_chain_type, dest_chain_type, message_size_kb, relay_fee_usd, initial_latency_s, retry_count, backoff_base_s, total_delivery_s, delivery_status, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
