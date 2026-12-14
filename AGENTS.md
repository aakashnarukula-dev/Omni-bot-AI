# Omni Bot AI

This repo contains the native Android memory app and its optional Firebase account and backup services. Start with [Android setup](README.md#install-and-use) and [cloud backup setup](backend/README.md). Use JDK 17 and the Android SDK and build tools listed in the app README. From the root run `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`.

For backend work, run `npm ci` from `backend/`, then run the [isolated Auth and Storage checks](backend/README.md#isolated-checks) with Firebase Emulator Suite and JDK 21. Use local fixture memories for app testing. Supply Firebase and backup configuration through the documented local properties. Verify the target Firebase project before deploying backend changes.
