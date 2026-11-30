# xPos

xPos is a native Android point-of-sale client written in Kotlin for accepting RGB stablecoins on Bitcoin over Lightning and on-chain RGB. It targets handheld Android POS terminals with integrated thermal printers and connects over HTTP/HTTPS to a configured `rgb-lightning-node` and LSP bridge (compatible with the UTEXO LSP API).

Development starts on Bitcoin `regtest` using a test RGB asset (`USDx`) and switches to `mainnet` `USDT` through configuration without code changes.

## Target platform and reference test device

xPos targets commercial Android POS handhelds with built-in 58mm or 80mm thermal printers (32-bit `armeabi-v7a` and 64-bit `arm64-v8a`, Android 7.1+ / API 25+, with or without Google Play Services). Hardware access stays behind pluggable interfaces so additional vendor printer SDKs or generic ESC/POS transports can be added without touching payment or UI code.

A Sunmi V2 serves as the low-end reference hardware for development and on-device testing:

| Spec | Reference test device (Sunmi V2) |
| --- | --- |
| Android OS | 7.1.1 (API 25) |
| CPU ABI | `armeabi-v7a` (32-bit ARM) |
| Memory | ~900 MB RAM (~370 MB available) |
| Display | 720x1440 (320 dpi, portrait) |
| Printer | Built-in 58mm thermal (`woyou.aidlservice.jiuiv5`), 384 dots wide, manual tear-off |
| Scanner | Built-in QR scanner service (`com.sunmi.sunmiqrcodescanner`) + camera |
| Google Play Services | Not installed |

Building against this baseline (`minSdk = 25`, `compileSdk = 34`, `targetSdk = 34`, shipping `armeabi-v7a` and `arm64-v8a`, no Play Services) keeps the app compatible with older entry-level POS devices as well as newer terminals. Because 900 MB of RAM and 32-bit ARM leave too little headroom for an embedded Rust Lightning node, xPos runs as a thin HTTP/HTTPS client against a remote `rgb-lightning-node` and LSP instance.

## Development phases

### Phase 1: Android POS client and Demo mode
- Build the Kotlin / Jetpack Compose app targeting `minSdk = 25` (`armeabi-v7a` and `arm64-v8a`).
- Implement `AssetAmount` integer arithmetic, `NetworkProfile` guards, Room transaction storage, encrypted settings with PIN protection, pluggable 58mm thermal receipt printing (starting with the Sunmi AIDL driver plus generic ESC/POS and no-printer fallback), and offline QR configuration scanning.
- Ship both `MockPaymentGateway` (local Demo mode with manual settlement and expiry triggers) and `LivePaymentGateway` (`rgb-lightning-node` + LSP REST clients).
- Verify HTTP contracts and domain logic with JVM unit tests (`MockWebServer`), then compile and install the debug APK on the connected test device over USB ADB.

### Phase 2: Local regtest stack with `USDx`
- Add `infra/regtest/` with Docker Compose (`bitcoind` regtest, `electrs`, `rgb-proxy`, merchant `rgb-lightning-node`, payer/LSP node, and a bootstrap script that issues `USDx` and opens an RGB Lightning channel to the merchant node).
- Forward the merchant node port to the test terminal with `adb reverse tcp:3001 tcp:3001`.
- Validate real `USDx` Lightning invoices (`lnbcrt...`), live settlement polling, on-chain RGB fallback transfers, and physical 58mm receipts end to end.

### Phase 3: Mainnet `USDT` cutover
- Switch the terminal to the `MAINNET` profile via Settings or QR config import with production HTTPS endpoints, bearer tokens, and the official pinned `USDT` asset ID.
- On-chain RGB `USDT` works immediately on mainnet; Lightning checkout activates as soon as the production LSP enables mainnet Lightning routing.

## Architecture and repository layout

```text
xpos/
├── app/
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── res/xml/network_security_config.xml
│       │   └── java/com/xpos/app/
│       │       ├── XposApp.kt                     # Manual DI container, printer lifecycle
│       │       ├── MainActivity.kt                # Portrait single-activity Compose host
│       │       ├── domain/model/
│       │       │   ├── AssetAmount.kt             # Exact integer base-unit amount logic
│       │       │   ├── NetworkProfile.kt          # REGTEST, SIGNET, TESTNET, MAINNET rules
│       │       │   └── PaymentModels.kt           # Channels, statuses, invoices, node status
│       │       ├── data/
│       │       │   ├── remote/
│       │       │   │   ├── RlnRestClient.kt       # rgb-lightning-node typed HTTP client
│       │       │   │   └── LspRestClient.kt       # LSP discovery and bridge HTTP client
│       │       │   ├── gateway/
│       │       │   │   ├── PaymentGateway.kt
│       │       │   │   ├── LivePaymentGateway.kt
│       │       │   │   └── MockPaymentGateway.kt
│       │       │   ├── local/
│       │       │   │   ├── XposDatabase.kt
│       │       │   │   ├── PaymentEntity.kt
│       │       │   │   └── PaymentDao.kt
│       │       │   └── settings/
│       │       │       ├── PosConfig.kt
│       │       │       ├── SettingsStore.kt       # Encrypted preferences + salted PIN hash
│       │       │       └── QrConfigParser.kt      # JSON and xpos-config:// parser
│       │       ├── hardware/
│       │       │   ├── printer/
│       │       │   │   ├── ReceiptPrinter.kt      # Vendor-neutral printer interface & formatter
│       │       │   │   ├── PrinterRegistry.kt     # Runtime driver detection & selection
│       │       │   │   ├── SunmiPrinterDriver.kt  # AIDL driver (woyou.aidlservice.jiuiv5)
│       │       │   │   ├── EscPosPrinterDriver.kt # Generic Bluetooth / serial ESC/POS driver
│       │       │   │   └── NoOpPrinterDriver.kt   # Fallback for terminals without printer
│       │       │   ├── QrScannerLauncher.kt       # Vendor scanner intent + ZXing Camera fallback
│       │       │   └── FeedbackController.kt      # Confirmation beep and vibration
│       │       └── ui/
│       │           ├── theme/Theme.kt
│       │           ├── keypad/                    # Direct asset keypad and channel selector
│       │           ├── payment/                   # QR checkout, countdown, status polling
│       │           ├── history/                   # Ledger filtered by active network, reprint
│       │           └── settings/                  # PIN lock, node config, printer & diagnostics
│       └── test/java/com/xpos/app/                # JVM unit tests and MockWebServer suites
└── infra/
    └── regtest/                                   # Phase 2 local regtest Docker stack (USDx)
```

Dependencies stay minimal to fit constrained Android 7.1 terminals: Jetpack Compose Material 3, OkHttp 4.12, `kotlinx-serialization-json` (zero reflection), Room 2.6 with KSP, ZXing Core 3.5.3, `zxing-android-embedded` 4.3.0, `com.sunmi:printerlibrary`, and `androidx.security:security-crypto`.

## Domain model and network profiles

Amounts are stored as 64-bit integer `baseUnits` paired with `precision` (default `6`, or the precision returned by `/listassets`) and `ticker` (`USDx` on regtest, `USDT` on mainnet). Floating-point types are never used for money arithmetic. Fiat conversion is out of scope; the cashier enters the asset amount directly.

Every payment record in Room stores its `network` (`DEMO`, `REGTEST`, `SIGNET`, `TESTNET`, `MAINNET`) so test receipts never mix with production totals.

| Profile | Default ticker | Expected BOLT11 prefix | Transport policy | Asset ID resolution |
| --- | --- | --- | --- | --- |
| `REGTEST` | `USDx` | `lnbcrt` | `https://`, or `http://` on `localhost` / LAN | Pinned ID or ticker lookup via `/listassets` |
| `SIGNET` | `USDT` | `lntbs` | `https://` (`http://` on `localhost` only) | Pinned ID or ticker lookup |
| `TESTNET` | `USDT` | `lntb` | `https://` (`http://` on `localhost` only) | Pinned ID or ticker lookup |
| `MAINNET` | `USDT` | `lnbc` | `https://` mandatory + bearer token required | Explicit pinned `assetId` required (ticker-only lookup disabled to prevent spoofing) |

## Payment flow and HTTP contracts

### Checkout sequence

1. Preflight queries `GET /get_info` on the LSP (if configured), `GET /nodeinfo` and `POST /assetbalance` on `rgb-lightning-node`, connects the LSP peer via `POST /connectpeer` when needed, and reads `rgb_htlc_min_msat` plus `offchain_inbound`.
2. For Lightning checkout, xPos calls `POST /lninvoice` with `amt_msat`, `expiry_sec`, `asset_id`, and `asset_amount`, then calls `POST /decodelninvoice` to verify that the returned `payment_hash`, `asset_id`, `asset_amount`, and BOLT11 network prefix match the request before rendering the QR code. When LSP bridge mode is enabled, xPos forwards the invoice to `POST /lightning_receive`.
3. Lightning settlement is polled every 2 seconds via `POST /invoicestatus` (with `GET /listpayments` fallback matched by `payment_hash`). Only explicit `Succeeded` or `Settled` completes the sale; timeouts or unknown responses never assume success.
4. For on-chain RGB fallback, xPos captures a baseline snapshot of existing transfer IDs with `POST /listtransfers`, creates the invoice with `POST /rgbinvoice` (`witness = false`), and polls `POST /refreshtransfers` plus `POST /listtransfers` every 5 seconds until a new transfer reaches `Settled` or `Failed`.
5. On settlement, xPos writes the transaction to Room, plays an audio/haptic confirmation, and prints the receipt if auto-print is enabled.

### Endpoint reference

`rgb-lightning-node` routes:
- `GET /nodeinfo` (`pubkey`, `num_usable_channels`, `rgb_htlc_min_msat`)
- `POST /listassets` (`{"filter_asset_schemas": ["Nia", "Ifa"]}`)
- `POST /assetbalance` (`{"asset_id": "..."}`)
- `POST /connectpeer` (`{"peer_pubkey_and_addr": "pubkey@host:port"}`)
- `POST /lninvoice` (`{"amt_msat": 3000, "expiry_sec": 300, "asset_id": "...", "asset_amount": 12500000}`)
- `POST /decodelninvoice` (`{"invoice": "..."}`)
- `POST /invoicestatus` (`{"invoice": "..."}`)
- `GET /listpayments`
- `POST /rgbinvoice` (`{"asset_id": "...", "amount": 12500000, "duration_seconds": 600, "min_confirmations": 1, "witness": false}`)
- `POST /refreshtransfers` (`{"filter": [], "skip_sync": false}`)
- `POST /listtransfers` (`{"asset_filter": {"type": "Id", "value": "..."}}`)

LSP routes:
- `GET /health`
- `GET /get_info`
- `POST /lightning_receive`

Every `POST` request to `rgb-lightning-node` sets `Content-Type: application/json`, even when the request body is `{}`. When a node on mainnet rejects Lightning with HTTP 403, the UI surfaces the error and offers a one-tap switch to on-chain RGB.

## Hardware abstraction (printers and scanners)

Printer support sits behind the `ReceiptPrinter` interface and a shared 58mm receipt layout formatter (32 characters per line, maximum bitmap width 384 dots, configurable cut/tear-off behavior):
- `SunmiPrinterDriver` binds asynchronously to `woyou.aidlservice.jiuiv5` via `InnerPrinterManager` on `Dispatchers.IO`, skips `cutPaper()` on cutter-less models such as the V2, and feeds 4 lines for manual tear-off.
- `EscPosPrinterDriver` outputs standard ESC/POS byte streams over Bluetooth SPP or local printer ports for non-Sunmi Android POS terminals.
- `NoOpPrinterDriver` keeps checkout working cleanly on standard Android devices without thermal hardware.

`PrinterRegistry` detects available vendor services at startup and lets the merchant override the active driver in Settings. Receipts include merchant name, timestamp, amount and ticker, network/channel badge, truncated payment hash or transfer reference, and a compact verification QR code.

QR configuration import checks for a vendor scanner service when present (such as `com.sunmi.sunmiqrcodescanner`) and falls back to `zxing-android-embedded` (Camera API1) on any Android camera without Google Play Services.

## Configuration and security

Merchant settings are locked behind a PIN prompt (initial default `1234`, changeable in Settings, stored as a salted SHA-256 digest). Endpoints and bearer tokens are stored in Android encrypted preferences with a guarded fallback for older Keystore quirks on Android 7.1.

`network_security_config.xml` restricts cleartext `http://` traffic to `localhost`, `127.0.0.1`, and local development addresses; remote hosts must use `https://`.

Settings can be provisioned in one scan using a JSON payload or an `xpos-config://` URI:

```json
{
  "merchantName": "xPos Store",
  "network": "REGTEST",
  "mode": "LIVE_NODE",
  "rlnUrl": "http://127.0.0.1:3001",
  "rlnToken": "",
  "lspUrl": "http://127.0.0.1:8080",
  "lspToken": "",
  "useLspBridge": false,
  "assetId": "",
  "ticker": "USDx",
  "precision": 6
}
```

## Local development workflow

Prerequisites on the development machine:
- JDK 17
- Android SDK with platform 34 and build-tools 35+
- Docker and Docker Compose (for Phase 2 regtest)
- An Android POS terminal (such as Sunmi V2) connected over USB with ADB debugging enabled, or an API 25+ emulator

Build, test, and install on the connected test device:

```bash
git clone https://github.com/bc1edi/xpos.git
cd xpos
./gradlew testDebugUnitTest
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.xpos.app/.MainActivity
```

Forward the local regtest `rgb-lightning-node` port to the terminal over USB:

```bash
adb reverse tcp:3001 tcp:3001
```

## Verification plan

Automated JVM tests (`./gradlew testDebugUnitTest`) cover:
- `AssetAmountTest`: keypad parsing, arbitrary decimals (`0`, `2`, `6`), overflow guards, and display formatting.
- `NetworkProfileTest`: BOLT11 prefix matching, mainnet HTTPS enforcement, and mainnet pinned `assetId` enforcement.
- `RlnRestClientTest` and `LspRestClientTest`: `MockWebServer` serialization, mandatory JSON headers, HTTP 403/500 handling, and timeouts.
- `LivePaymentGatewayTest`: baseline transfer snapshot isolation for on-chain RGB polling and invoice amount verification.
- `ReceiptFormatterTest`: 32-column 58mm receipt wrapping and ESC/POS command output.
- `QrConfigParserTest` and `PinHasherTest`: config payload validation and salted PIN checks.

On-device verification (run on the Sunmi V2 test terminal) checks printer driver auto-detection, portrait layout legibility at 720x1440, Demo checkout with audio/vibration and 58mm receipt output, history totals and reprint, PIN lock, camera QR config scan, and live `REGTEST` `USDx` settlement once Phase 2 is up.
