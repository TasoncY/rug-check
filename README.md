# RugCheck — Solana token risk check

Read-only risk scoring for any Solana token mint. Paste a contract address, get a 0–100 risk score in ~5 seconds — from free public data (Solana RPC, DexScreener, RugCheck.xyz).

**Live service: https://rug.1899981.xyz/** (also live: https://rug.tasonc.de5.net/)

## What it checks

- **Mint authority** — can the deployer still mint more supply?
- **Freeze authority** — can holder accounts be frozen?
- **Top 10 holder share** — how concentrated the supply is
- **LP locked / burned** — can the pool be rugged by withdrawing liquidity?
- **Pair age and liquidity**

## Scoring

| Score | Band |
|------:|------|
| 0–24 | Low |
| 25–49 | Medium |
| 50–74 | High |
| 75–100 | Critical |

Every flag is shown with the numbers behind it. Examples:

- USDC: **45 (medium)** — mint + freeze are both still set, which is normal for USDC
- WIF: **6**, BONK: **6**

## Pricing

- **Free:** 5 checks per IP per day. No signup, no wallet connect.
- **Single check:** $0.25, pay in USDC on Solana.
- **Bulk:** 1000 checks for $50 ($0.05 each), pay in USDC, get an API key.

## API

```
GET /v1/check/{mint}            # risk score + flags (free quota, or X-API-Key)
POST /v1/buy {"pack": "single" | "1000"}   # create a USDC order, get a Solana Pay link
GET /v1/order/{order_id}        # order status; API key shown once after payment
GET /v1/check/{mint} -H "X-API-Key: rk_..."  # paid checks, 1 credit each
GET /health                     # service status
GET /public                     # recent public checks
```

Payment is matched on-chain via Solana Pay reference (exact $0.25 for a single check — pay through the wallet link on the page; manual transfers without the order link may not match).

## Disclaimer

A score is a signal, not a guarantee. A low score does not mean a token is safe — permissions and holdings can change after the check. This is not financial advice and not an audit. DYOR.
