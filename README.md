# xPos

xPos is an Android point-of-sale app for accepting USDT on Bitcoin through the UTEXO Lightning Service Provider (LSP). It targets the Sunmi V2 handheld terminal.

## Target hardware

| Spec | Sunmi V2 |
| --- | --- |
| Android version | 7.1.1 (API 25) |
| CPU ABI | `armeabi-v7a` (32-bit ARM) |
| Memory | ~900 MB RAM |
| Display | 720x1440 (320 dpi, portrait) |
| Printer | Built-in 58mm thermal (`woyou.aidlservice.jiuiv5`), 384 dots wide, manual tear-off |
| Google Play Services | Not installed |

The Sunmi V2 has 900 MB of RAM and a 32-bit ARM CPU, which leaves too little memory for an embedded `rgb-lightning-node` on the terminal. xPos runs as a native Kotlin client over HTTP/HTTPS against a configured `rgb-lightning-node` and `utexo-lsp` instance, with a local Demo mode for offline testing.

## Capabilities

- Direct USDT amount entry on a portrait numeric keypad using integer base units (6 decimals by default, or the precision returned by the node), with no fiat conversion.
- Primary checkout over Lightning and RGB via `utexo-lsp` and `rgb-lightning-node`, plus a switch to on-chain RGB USDT invoices when Lightning is unavailable or inbound liquidity is insufficient.
- Local Demo mode that generates scannable test QR codes and exposes manual controls to simulate payment confirmation or expiry on the terminal.
- Automatic or manual 58mm receipt printing via `com.sunmi:printerlibrary`, formatted at 32 characters per line with a verification QR code and paper feed for manual tear-off (Sunmi V2 has no auto-cutter).
- Local Room (SQLite) transaction history with daily USDT totals, payment status tracking, and receipt reprinting.
- PIN-protected merchant settings (default `1234`, stored as a salted SHA-256 hash) for LSP and node endpoints, bearer tokens, USDT asset ID, expiry window, and printer preferences.
- QR configuration import using the built-in Sunmi scanner (`com.sunmi.sunmiqrcodescanner`) with an offline ZXing Camera API1 fallback so no Google Play Services are required.

## Network support and UTEXO status

In current UTEXO releases, RGB-over-Lightning on `rgb-lightning-node` and `utexo-lsp` runs on test networks (`regtest`, `testnet`, `signet`). On Bitcoin `mainnet`, `rgb-lightning-node` rejects Lightning routes with HTTP 403 and supports on-chain RGB transfers only. When Lightning is unavailable or inbound USDT capacity is lower than the requested amount, xPos lets the cashier switch to an on-chain RGB invoice.

## Backend HTTP contracts

`rgb-lightning-node` endpoints used by xPos:

- `GET /nodeinfo` reads the node pubkey, usable channel count, and `rgb_htlc_min_msat`.
- `POST /listassets` resolves the USDT `asset_id` and `precision` from the configured ticker when no asset ID is pinned.
- `POST /assetbalance` reads `offchain_inbound` and `settled` balances.
- `POST /connectpeer` connects to the LSP peer discovered through `utexo-lsp`.
- `POST /lninvoice` and `POST /decodelninvoice` create BOLT11 RGB invoices and verify `payment_hash` and `asset_amount`.
- `POST /invoicestatus` and `GET /listpayments` poll Lightning settlement.
- `POST /rgbinvoice`, `POST /refreshtransfers`, and `POST /listtransfers` issue on-chain RGB invoices and watch for settlement against a baseline snapshot of existing transfer IDs.

`utexo-lsp` endpoints used by xPos:

- `GET /health` checks service availability.
- `GET /get_info` discovers LSP peer info, supported assets, and channel limits.
- `POST /lightning_receive` handles the optional LSP bridge receive flow.

Every `POST` request to `rgb-lightning-node` sends `Content-Type: application/json`, including empty `{}` bodies. Bearer tokens are stored locally using Android encrypted preferences and sent via the `Authorization: Bearer` header.

## QR configuration format

Merchant settings can be loaded by scanning a JSON payload or an `xpos-config://` URI from the Settings screen:

```json
{
  "merchantName": "Store Name",
  "lspUrl": "https://lsp.example.com",
  "lspToken": "optional-lsp-bearer-token",
  "rlnUrl": "https://rln.example.com",
  "rlnToken": "optional-rln-bearer-token",
  "assetId": "rgb:...",
  "ticker": "USDT",
  "precision": 6,
  "mode": "LIVE_UTEXO"
}
```

Remote endpoints require `https://`. Plain `http://` is restricted by Android network security configuration to `localhost`, `127.0.0.1`, and local development addresses.

## Requirements

- JDK 17
- Android SDK with platform 34 (`compileSdk = 34`, `minSdk = 25`)
- Sunmi V2 connected via USB with ADB debugging enabled, or an Android API 25+ emulator for UI checks without thermal printing

## Build and install

```bash
git clone https://github.com/bc1edi/xpos.git
cd xpos
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.xpos.sunmi/.MainActivity
```

When testing against a local `regtest` node on your development machine, forward the RLN port over USB and set `rlnUrl` to `http://127.0.0.1:3001`:

```bash
adb reverse tcp:3001 tcp:3001
```

## Tests

```bash
./gradlew testDebugUnitTest
```

JVM unit tests run with JUnit 4, `kotlinx-coroutines-test`, and OkHttp `MockWebServer`. They cover USDT base-unit arithmetic, `rgb-lightning-node` and `utexo-lsp` HTTP parsing and error handling, on-chain transfer baseline watching, QR configuration parsing, and salted PIN hashing.

## Status

Architecture and specifications are defined; the Android Kotlin project implementation is in progress.
