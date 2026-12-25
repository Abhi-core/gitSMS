<p align="center">
  <img src="app/data/images/gitsms_logo_dark.png" alt="gitSMS - Local SMS API Gateway" width="75%" />
</p>

# 📨 gitSMS

An open-source, privacy-focused, cross-platform solution to host a local **SMS API Server & Webhook Gateway** on Android or Desktop.

- **Local-first & Private**: No telemetry, no cloud middlemen, no ads. All SMS sending and webhook forwarding run directly on your device and local network.
- **Android SMS Gateway**: Turn any Android 9+ (64-bit) phone into an HTTP SMS API server using your default SIM.
- **Inbound SMS Webhooks**: Forward received SMS messages to your own HTTP/HTTPS endpoint with optional HMAC-SHA256 signatures (`X-OpenSMS-Signature`).
- **Desktop & USB Modem Support**: Run via GUI or CLI on Linux and Windows using AT-command-compatible USB modems (e.g., Quectel EC200U).

---

## 🧑‍💻 Quickstart Guide

### 📱 Android Platform
Minimum **Android 9** (`arm64-v8a`) is required.

1. **Get the APK**:
   - Build automatically via the **Android APK** GitHub Actions workflow (`.github/workflows/androidApk.yml`) and download the `gitSMS-android-apk` artifact, **or** build locally with Buildozer (see [Building from Source](#-building-from-source)).
2. **Install**:
   - Transfer the `.apk` to your phone and install it (allow **Install unknown apps** and temporarily allow Play Protect if prompted), or install via USB:
     ```powershell
     adb install -r app/bin/*.apk
     ```
3. **Grant Restricted SMS Permissions (Android 13+)**:
   - Android restricts SMS permissions for sideloaded APKs by default:
     1. Open **Settings → Apps → gitSMS**.
     2. Tap the **⋮** menu (top-right) → **Allow restricted settings**.
     3. Open **Permissions** and grant **SMS** (and **Notifications**).
4. **Start the Server**:
   - Launch **gitSMS** and tap **Start Server**.
   - Generate your first API key when prompted and store it securely.

---

### 🖥️ Desktop Platform (Linux & Windows)
Connect a USB development board or GSM/LTE modem that supports `AT` commands over a serial port (e.g., EC200U).

> **Linux note:** `ModemManager` may claim the serial port automatically. Stop/disable it if needed:
> ```bash
> sudo systemctl stop ModemManager
> sudo systemctl disable ModemManager
> ```

#### CLI Mode
```bash
cd app
pip install -r req_cli.txt
python openSmsCli.py --help
```

- **Interactive Mode** (recommended first run to generate an API key):
  ```bash
  python openSmsCli.py interactive --serial /dev/ttyUSB0   # Windows: COM1
  # Inside the prompt:
  # gitSMS> newkey
  # gitSMS> help
  ```
- **Foreground Mode**:
  ```bash
  python openSmsCli.py run --serial /dev/ttyUSB0
  ```
- **Background Mode**:
  ```bash
  python openSmsCli.py start --serial /dev/ttyUSB0
  ```

#### GUI Mode
```bash
cd app
pip install -r requirements.txt
python main.py
```

---

## 🧪 Using the API

Find the device's LAN IP shown in the app (e.g., `192.168.1.50:9292`) and send an SMS:

```bash
curl -i -X POST 'http://192.168.1.50:9292/sms/' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{"number": "+1234567890", "text": "Hello from gitSMS!"}'
```

### 🔐 Remote Settings & Control API
Every `/api/` route requires an API key with the `settings:write` scope (`POST /sms/` requires `sms:write`).

> **Security note:** The API uses Bearer keys over plain HTTP (no TLS/CORS). Keep it on your trusted LAN or behind a VPN/authenticated tunnel—never expose the port directly to the public internet.

- **Create a scoped key**:
  ```bash
  curl -sS -X POST 'http://192.168.1.50:9292/api/keys' \
    -H "Authorization: Bearer $GITSMS_KEY" \
    -H 'Content-Type: application/json' \
    -d '{"name": "sms-proxy", "scopes": ["sms:write"]}'
  ```
- **Health & Status**:
  ```bash
  curl -sS -H "Authorization: Bearer $GITSMS_KEY" 'http://192.168.1.50:9292/api/health'
  curl -sS -H "Authorization: Bearer $GITSMS_KEY" 'http://192.168.1.50:9292/api/status'
  ```
- **Read / Update Settings**:
  ```bash
  curl -sS -H "Authorization: Bearer $GITSMS_KEY" 'http://192.168.1.50:9292/api/settings'
  ```
  `PUT /api/settings` replaces the writable settings object (include the `revision` from `GET`; stale revisions return `409`). If you change `port`, trigger a restart with:
  ```bash
  curl -sS -X POST 'http://192.168.1.50:9292/api/server/restart' \
    -H "Authorization: Bearer $GITSMS_KEY"
  ```

For the full API contract, see [docs/remote-api.md](./docs/remote-api.md).

---

## 📥 Receiving SMS via Webhooks (Android)

**gitSMS** can forward every incoming SMS to your HTTP/HTTPS endpoint. Webhook delivery runs in the background service even if the API server is stopped.

### Setup
1. Open **Settings** in the app and scroll to **Webhook (Inbound SMS)**.
2. Enter your **Webhook target** (`http://` or `https://`, without embedded `user:pass@` credentials).
3. Optionally set a **Signing Secret**.
4. Enable the switch, tap **Save**, and tap **Send Test Webhook** (`event: "webhook.test"`).

### Payload & Signature Verification
```json
{
  "event": "sms.received",
  "delivery_id": "6f1c2f5e-0d7a-4c55-9f0e-2b1c8b7f0a11",
  "received_at": "2026-11-19T14:32:10+05:30",
  "sent_at": "2026-11-19T09:01:58+00:00",
  "from": "+14155552671",
  "text": "Hello from a real SMS",
  "parts": 1,
  "sim": {"subscription_id": 1, "slot": 0}
}
```

When a signing secret is configured, verify the `X-OpenSMS-Signature` header using HMAC-SHA256 over the raw request body:

```python
import hashlib, hmac

expected = "sha256=" + hmac.new(
    b"your-secret", raw_body, hashlib.sha256
).hexdigest()
assert hmac.compare_digest(expected, request.headers["X-OpenSMS-Signature"])
```

- Any `2xx` response marks the delivery successful; failures/timeouts (10s) retry with backoff (default `5s`, `30s`, max 3 attempts).
- Up to 100 pending deliveries are persisted on disk across restarts.
- See [docs/webhook/receiver_test.md](./docs/webhook/receiver_test.md) for quick local testing.

---

## 🧩 Building from Source

### Android APK (GitHub Actions)
Push to `main` or `develop` (or run **Actions → Android APK → Run workflow** manually) to build the debug APK via [androidApk.yml](./.github/workflows/androidApk.yml) and download `gitSMS-android-apk`.

### Android APK (Local Linux / WSL2)
```bash
sudo apt-get update && sudo apt-get install -y \
  ant autoconf automake ccache cmake g++ gcc lbzip2 libffi-dev libltdl-dev \
  libtool libssl-dev make openjdk-17-jdk patch patchelf pkg-config unzip wget zip \
  git python3 python3-venv python3-dev libcairo2-dev libjpeg-dev zlib1g-dev

# Rust is required to compile pydantic-core for Android
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
source "$HOME/.cargo/env"

cd app
python3 -m venv .venv
source .venv/bin/activate
pip install -r req_android.txt
buildozer -v android debug
```

---

## 📚 Tech Stack

- **API Server**: [FastAPI](https://github.com/fastapi/fastapi) + [Uvicorn](https://www.uvicorn.org/)
- **UI**: [Kivy](https://kivy.org/) + [KivyMD](https://github.com/kivymd/kivymd)
- **Android Integration**: [PyJNIus](https://github.com/kivy/pyjnius) (`SmsManager` & `BroadcastReceiver`)
- **Desktop Modem & Network**: [PySerial](https://www.pyserial.com/docs) & [psutil](https://psutil.readthedocs.io/stable/)

---

## 📄 License

Licensed under the [Apache License 2.0](./LICENSE).
`gitSMS` is a rebranded derivative of [OpenSMS](https://github.com/daslearning-org/OpenSMS) by Abijith PB
