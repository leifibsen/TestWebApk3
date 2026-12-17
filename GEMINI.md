# TestWebApk3 — Projektinstruktioner

## Overblik
- Appen er en videnskabelig lommeregner med portræt-layout til både Flutter Web (`gh-pages`) og Android APK (`TestWebApk3.apk`).
- Historik synkroniseres mod Supabase-tabellen `public.testwebapk_beregninger`.

## Android & GitHub Actions (`.github/workflows/build.yml`)
- Brug altid Android v2 embedding og filnavnet `android/build.gradle` (undgå tastefejl som `build.cradle`).
- `gradle-wrapper.properties` skal ligge under `android/gradle/wrapper/gradle-wrapper.properties`.
- Hold versionerne for Gradle, Android Gradle Plugin (AGP) og Kotlin opdateret og kompatible med Flutter-sdk'en i workflowet.
- Sørg for, at Android-ressourcer (`ic_launcher`, `LaunchTheme`, `NormalTheme` under `android/app/src/main/res/`) findes eller genereres inden `flutter build apk --release`.
- Ved `HTTP 429` fra Maven Central under et build: prøv at køre workflowet igen, før du ændrer konfigurationen.

## Arbejdsform
- Gennemgå filstier, navne og versioner samlet før commit, så vi undgår unødige build-runder.
