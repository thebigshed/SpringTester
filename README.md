# SpringTester

The Android "Basic Views Activity" template (two fragments with navigation), started as the spring tester app. See `Qt/SpringTester-Qt` and `JavaScript/springtester-webdev` for the working versions.

## Status

Template only.

## Requirements

- Android Studio (or the Gradle wrapper with a JDK 17+)
- minSdk Version, targetSdk Version

Built with Kotlin and Android Views (XML layouts). Application ID: `com.thebigshed.springtester`.

## Build and run

```sh
./gradlew assembleDebug        # APK in app/build/outputs/apk/debug/
./gradlew installDebug         # install on a connected device
```

Or open the folder in Android Studio and press Run.

## Project layout

```
app/src/main/
java/com/thebigshed/springtester/FirstFragment.kt
java/com/thebigshed/springtester/MainActivity.kt
java/com/thebigshed/springtester/SecondFragment.kt
```

## Licence

Private, all rights reserved.
