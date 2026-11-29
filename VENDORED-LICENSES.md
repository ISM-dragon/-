# Third-party licenses

This project is licensed under **AGPL-3.0-or-later** (see [`LICENSE`](../LICENSE)).
It depends on the following third-party components, each under its own license.

## Android app (`app/`)

| Dependency | License |
|---|---|
| Kotlin, Coroutines, Kotlinx Serialization | Apache-2.0 |
| Jetpack Compose, Material 3 | Apache-2.0 |
| AndroidX (Room, WorkManager, Lifecycle, Navigation, DataStore) | Apache-2.0 |
| Media3 (ExoPlayer, Transformer) | Apache-2.0 |
| Retrofit, OkHttp | Apache-2.0 |
| Coil | Apache-2.0 |
| Robolectric, Roborazzi, JUnit | Apache-2.0 / MIT / EPL-1.0 |
| Google Services / Firebase plugins | Apache-2.0 / Google SDK terms |

## Processing gateway (`gateway/`)

| Dependency | License |
|---|---|
| FastAPI | MIT |
| Uvicorn | BSD-3-Clause |
| Pydantic | MIT |

## Desktop pipeline (`pipeline/`)

| Dependency | License |
|---|---|
| WhisperX / faster-whisper | BSD-2-Clause / MIT |
| SpeechBrain | Apache-2.0 |
| ONNX Runtime | MIT |
| OpenCV | Apache-2.0 |
| FFmpeg | LGPL-2.1-or-later / GPL-2.0-or-later (build configuration dependent) |

FFmpeg is used as a separate external process; the AGPL obligations of this
project do not change its own licensing, but if you build FFmpeg with GPL
components your combined distribution may carry additional obligations.

## Notes

- Exact versions and transitive dependencies are resolved by
  `gradle/libs.versions.toml`, `app/build.gradle.kts`, and
  `gateway/requirements.txt`.
- If you add a dependency, add its license entry here.
