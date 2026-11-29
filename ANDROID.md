# Android build

The Android app is a native Kotlin + Jetpack Compose project under `app/` (namespace `com.example`, applicationId `com.aistudio.opuspro.apk`). Generated build outputs are excluded from version control.

## Build requirements

Install Java 17 JDK, Android SDK command-line tools, Android platform 36, and Android build tools. Then run:

```sh
./gradlew :app:assembleDebug --no-daemon
```

The debug APK is produced at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Tests and checks

```sh
./gradlew :app:testDebugUnitTest --no-daemon
./gradlew :app:lint --no-daemon
```

CI runs the JVM unit tests and a debug APK build on every pull request, and a tagged `android-v*` release pipeline in `.github/workflows/build_and_publish_apk.yml`.

## Runtime note

The project started as a desktop application: its deep processing pipeline is Python-based (WhisperX, SpeechBrain, ONNX Runtime, OpenCV, FFmpeg) and lives in `pipeline/`. That desktop Python pipeline is intentionally not spawned from the Android APK; it is not an Android-native runtime. On Android the app performs local export through Media3 (clipping, reframing, caption burning, watermark) and routes deep analysis to the remote processing Gateway API (`gateway/`) or to on-device heuristic engines in `app/src/main/java/com/example/domain/analysis`. A message in Social Hub directs users to the desktop build for full local processing.

## License

The project is licensed under AGPL-3.0-or-later. See `LICENSE` and `VENDORED-LICENSES.md`.
