# GATE CS Mock tablet app: update files

Android app files for the GATE CS Sunday Mock tablet app. Only built APKs and a version file live here:
no source code, no signing key, no test papers or answers.

- `apk/GateMock-<version>.apk`: the app (Android 7.0+). To install on a tablet, open the file and tap Install.
- `version.json`: latest version, APK link and its SHA-256. The app checks the copy at
  https://gate-mock-tablet.vercel.app/version.json and verifies the SHA-256 before it installs an update.
