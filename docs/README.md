# Kunai for Android TV

Kunai is a native Android player for browsing anime, movies, and series.
On Android TV, use the remote to browse the catalog and watch with Media3.

## Get started

1. Install JDK 17 and Android SDK Platform 37 on your development machine.
2. Connect an Android TV device or start a TV emulator running Android 8.0 (API 26) or later.
3. From the repository root, run the following commands with the TV available to ADB.

   ```sh
   cd apps/android
   ./gradlew :app:installDebug
   ```

4. Open **Kunai** from the TV’s apps screen and select a title.
