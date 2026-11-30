# Harkoo — Polymarket PolyBolt TWAP60 setup

RTDS price topics were retired on 2026-11-30. This version no longer starts the old RTDS price websocket. It uses the official `polymarket-client` SDK and authenticated PolyBolt Chainlink 60-second TWAP stream.

## Required Render Environment variables

- `POLYMARKET_PRIVATE_KEY`: signer private key. Required for authenticated PolyBolt price access even when real-money trading is OFF. Keep it secret.
- `CHAINLINK_API_KEY`: Chainlink provider API key used by Polymarket PolyBolt.
- `POLYMARKET_WALLET_ADDRESS`: optional for the price feed; if omitted, the bot derives the signer address from `POLYMARKET_PRIVATE_KEY`. Real-money trading still requires the wallet address in its own setup.

The bot uses `AsyncSecureClient.create()` to derive/retrieve CLOB API credentials and `CryptoTwapPriceSpec` with `provider="chainlink"` and `provider_api_key=CHAINLINK_API_KEY`. Do not manually create `POLYMARKET_API_KEY`, `POLYMARKET_API_SECRET`, or `POLYMARKET_API_PASSPHRASE`; the SDK handles them.

## Price policy

- Live reference price (`Now`): authenticated PolyBolt `prices.crypto.twap`, provider `chainlink`, 60-second TWAP only.
- No Binance, Coinbase, or spot price is substituted for the live Chainlink reference price.
- Opening price: the exact official Chainlink TWAP60 at the window start; if it is not received, the bot waits for the Polymarket open endpoint and uses it only after it stabilizes. It does not average already-smoothed TWAP values to invent an open.
- Final fallback used for internal forecast settlement: the official TWAP60 nearest the window end, or the last received official TWAP60 if the exact end update is missing. This is separate from the market's authoritative Polymarket resolution.

## Deploy

Keep the existing Render start/build commands. Ensure `requirements-live.txt` is installed by the build command. Deploy, then inspect Logs for `PolyBolt subscribing to official Chainlink TWAP60`. The dashboard `/health` endpoint should show `polybolt.connected=true`, `polybolt.authed=true`, a recent `polybolt.last`, and fresh per-coin `tick_age_sec`. If the SDK cannot authenticate or subscribe, the reconnect reason is shown in `polybolt.error`; the bot pauses signals rather than substituting another provider.

**Security:** never share the private key or Chainlink API key in screenshots, chat, logs, or source control. Rotate any secret that has been exposed. Keep real-money trading disabled until all required TWAP symbols have been verified in logs.
