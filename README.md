# TaskNest (Kotlin + Jetpack Compose starter)

Package: com.example.tasknest | minSdk 26 | targetSdk 35

## Open & run
1. Unzip on your computer. In Android Studio: File > Open > select the TaskNest folder.
2. Wait for Gradle sync (internet needed the first time; accept any upgrade prompts).
3. Press Run on a device or emulator.

## Build APK (install on a phone)
Build > Build Bundle(s) / APK(s) > Build APK(s)
Output: app/build/outputs/apk/debug/app-debug.apk
Terminal: ./gradlew assembleDebug

## Build AAB (Google Play)
Build > Generate Signed App Bundle / APK > Android App Bundle > create a keystore > release.
Output: app/build/outputs/bundle/release/app-release.aab
Terminal: copy keystore.properties.example to keystore.properties, fill it in, then ./gradlew bundleRelease

## Before publishing
- Change applicationId/namespace from com.example.tasknest to your own.
- Keep targetSdk at Google Play's current requirement.
- Back up your keystore; you cannot update the app without it.
