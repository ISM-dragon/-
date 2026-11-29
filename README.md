# ISM (Opus Pro AI)

AI-powered one-click video repurposing: analyze a long video, detect clip-worthy
moments, generate dynamic captions, score virality, export vertical clips, and
publish to social platforms through an external gateway.

مشروع إعادة توظيف الفيديو بالذكاء الاصطناعي: تحليل فيديو طويل، اكتشاف اللقطات
القابلة للانتشار، ترجمات حركية، حساب درجة الانتشار، تصدير عمودي، ونشر اجتماعي
عبر بوابة خارجية. التحليل التقني الكامل بالعربية في
[`docs/ANALYSIS_AR.md`](docs/ANALYSIS_AR.md).

## Components

| Component | Path | Stack | Role |
|---|---|---|---|
| Android app | `app/` | Kotlin + Jetpack Compose + Room + WorkManager + Media3 | Full UI, local database, on-device export, background processing |
| Processing gateway | `gateway/` | Python FastAPI + SQLite | Remote processing HTTP API, multi-provider AI routing, social publishing (OAuth, scheduling, daily limits) |
| Desktop pipeline | `pipeline/` | Python (WhisperX, ONNX, FFmpeg) | Deep processing on desktop: ASR, diarization, captions, rendering |

## Quick start

### Android app

```sh
./gradlew :app:assembleDebug --no-daemon
```

See [`ANDROID.md`](ANDROID.md) for requirements and CI behavior.

### Gateway

```sh
cd gateway
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PROVIDER_MODE=mock uvicorn main:app --host 127.0.0.1 --port 8787
```

Configuration variables are documented in `gateway/.env.example`.

### Desktop pipeline

See [`docs/REAL_PIPELINE.md`](docs/REAL_PIPELINE.md) and
`pipeline/pyproject.toml`.

## Tests

```sh
# Android JVM unit tests
./gradlew :app:testDebugUnitTest --no-daemon

# Gateway tests
cd gateway
pip install -r requirements-dev.txt
python -m pytest tests -q
```

## Documentation

- [`docs/ANALYSIS_AR.md`](docs/ANALYSIS_AR.md) — full technical analysis (Arabic)
- [`docs/REAL_PIPELINE.md`](docs/REAL_PIPELINE.md) — desktop pipeline contract
- [`docs/REPOSITORY_SYNC_ARCHITECTURE.md`](docs/REPOSITORY_SYNC_ARCHITECTURE.md) — sync architecture
- [`docs/android/PROCESSING_GATEWAY_AUDIT.md`](docs/android/PROCESSING_GATEWAY_AUDIT.md) — gateway audit
- [`docs/ai/GEMINI_PROVIDER_AUDIT.md`](docs/ai/GEMINI_PROVIDER_AUDIT.md) — AI provider audit
- [`docs/reports/`](docs/reports/) — session improvement and sync reports
- [`SOCIAL-HUB.md`](SOCIAL-HUB.md) — social gateway contract

## Security

API keys are encrypted on device with Android Keystore (AES-256-GCM) and stored
server-side through the gateway's secret vault; neither surface exposes secret
values through ordinary APIs. The gateway enforces HTTPS and rejects local or
private-network source URLs (SSRF protection). Set a strong `GATEWAY_TOKEN` on
any remotely reachable gateway instance.

## License

AGPL-3.0-or-later. See [`LICENSE`](LICENSE) and [`VENDORED-LICENSES.md`](VENDORED-LICENSES.md).
