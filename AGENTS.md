## Cursor Cloud specific instructions

### Project overview

AI-Based Crop and Disease Recognition Mobile App. A Flutter mobile app using TFLite models for on-device crop identification and disease detection, plus a Jupyter notebook for model training.

The project source lives inside `AI-Based-Crop-and-disease-Recognition-Mobile-App-master/` (extracted from the zip archive at repo root). The Flutter project is at `AI-Based-Crop-and-disease-Recognition-Mobile-App-master/crop_identification_final/`.

### Required environment

| Tool | Version | Location |
|------|---------|----------|
| Flutter SDK | 1.22.6 (Dart 2.10.5) | `/opt/flutter` |
| Android SDK | 28.0.3 (platforms 27-29) | `/opt/android-sdk` |
| Java | OpenJDK 11 | `/usr/lib/jvm/java-11-openjdk-amd64` |
| Python | 3.12 | system |

### Environment variables (must be set before running Flutter/Android commands)

```sh
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export ANDROID_HOME=/opt/android-sdk
export ANDROID_SDK_ROOT=/opt/android-sdk
export PATH="/opt/flutter/bin:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:/home/ubuntu/.local/bin:$JAVA_HOME/bin:$PATH"
```

### Key commands

| Task | Command | Working directory |
|------|---------|-------------------|
| Install deps | `flutter pub get` | `AI-Based-Crop-and-disease-Recognition-Mobile-App-master/crop_identification_final/` |
| Lint | `flutter analyze` | same |
| Test | `flutter test` | same |
| Build debug APK | `flutter build apk --debug` | same |

### Known issues / gotchas

- **Widget test is broken in the repo.** `test/widget_test.dart` is the default Flutter counter-app smoke test; it does not match the actual app UI and always fails. This is a pre-existing issue, not an environment problem.
- **Android V1 embedding.** The project uses the deprecated Flutter Android V1 embedding. Flutter 1.22.6 supports it; newer Flutter versions reject it.
- **minSdkVersion vs TFLite.** The `tflite` pub package resolves to a native library requiring minSdkVersion 21, but `build.gradle` specifies 19. To build the APK, temporarily change `minSdkVersion` to 21 in `android/app/build.gradle`.
- **Java 21 incompatible.** The project's Gradle 5.x does not work with Java 21. Java 11 is required.
- **tflite in dev_dependencies.** The `tflite: 1.0.4` package is listed under `dev_dependencies` in `pubspec.yaml`, which appears to be a bug—it should be under `dependencies`.
- **Jupyter notebook.** `crop_identification.ipynb` is a Colab notebook for model training. It requires a GPU and the original dataset to run fully; in this environment you can validate it parses and the Python ML libraries are available.
- **sky_engine permissions.** After extracting Flutter SDK, run `sudo chmod -R a+rX /opt/flutter` to fix permission issues with the cached `sky_engine` package.
