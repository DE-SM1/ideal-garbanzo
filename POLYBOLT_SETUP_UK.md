# Harkoo — Polymarket PolyBolt TWAP60 setup

## Required Render Environment variables

- `POLYMARKET_PRIVATE_KEY`: signer private key for the Polymarket wallet. Keep it secret.
- `CHAINLINK_API_KEY`: Chainlink provider API key used by Polymarket PolyBolt.
- `POLYMARKET_WALLET_ADDRESS`: optional; if omitted, the bot derives the signer address from `POLYMARKET_PRIVATE_KEY`.

The bot uses the official `polymarket-client` `AsyncSecureClient.create()` flow to derive/retrieve CLOB API credentials. Do not manually create `POLYMARKET_API_KEY`, `POLYMARKET_API_SECRET`, or `POLYMARKET_API_PASSPHRASE`; the SDK handles them.

## Price policy

- Live reference price: authenticated Polymarket PolyBolt `prices.crypto.twap`, provider `chainlink`, 60-second TWAP only.
- No spot, Binance, Coinbase, or locally calculated price is used as a replacement.
- Opening price: Polymarket Gamma `priceToBeat` / Polymarket crypto-price `openPrice` only. If unavailable after 30 seconds, the window has no confirmed open and signals are disabled.
- Closing/result price: Polymarket Gamma `finalPrice` / Polymarket crypto-price `closePrice` only. If unavailable, result remains unresolved; no local TWAP/last-tick substitution.

## Deploy

Keep the existing Render start/build commands. Ensure `requirements-live.txt` is installed by the build command. Deploy, then inspect Logs for `Polymarket authenticated SDK client ready`, `PolyBolt subscribing Chainlink TWAP60`, and `PolyBolt first TWAP60`. If a symbol is unsupported by the Chainlink provider, its subscription error is logged independently and that symbol stays unavailable.

**Security:** never share the private key or Chainlink API key in screenshots, chat, logs, or source control. Rotate any secret that has been exposed. Keep real-money trading disabled until all required TWAP symbols have been verified in logs.
