# Geely Battery releases

Public binary distribution for the Android Automotive Geely Battery app.

The application source remains in a separate private repository. This
repository contains only release metadata and signed APKs.

## Downloads

- [Latest release](https://github.com/Timoteohss/geelybattery_releases/releases/latest)
- [Updater manifest](https://github.com/Timoteohss/geelybattery_releases/releases/latest/download/latest.json)

Each release provides:

- `geelybattery-vX.Y.Z.apk`: signed arm64 Android APK.
- `latest.json`: version, package, size, SHA-256, download URL, and installation
  compatibility metadata.

The APK is intended for the project's Android Automotive head unit and may
require privileged installation. Do not install APKs whose SHA-256 or signing
certificate does not match the published metadata and installed application.
