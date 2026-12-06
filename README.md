# RETINA — Windows, Android + macOS Releases

**RETINA** is an offline AI-assisted diabetic retinopathy research prototype for supported color fundus image analysis.

This public repository distributes packaged Windows and Android application builds and macOS research previews.

> The main RETINA source code, research scripts, model-development files, and technical project history remain in a separate private repository.

## Downloads

The final public release should contain:

- **Android:** `RETINA_ANDROID_FINAL.apk`
- **Windows:** `RETINA_WINDOWS_FINAL.zip`
- **Checksums:** `RETINA_FINAL_SHA256.txt`

After the release is published, the direct latest-download links are:

### Android
`https://github.com/ElnathanCoding/RETINA-Releases/releases/latest/download/RETINA_ANDROID_FINAL.apk`

### Windows
`https://github.com/ElnathanCoding/RETINA-Releases/releases/latest/download/RETINA_WINDOWS_FINAL.zip`

## macOS — Apple Silicon (preview)

A native ARM64 macOS build completed locally on December 7, 2026. All five original model integrity checks, zero-input model invocations, and a synthetic non-fundus rejection smoke test passed. Local code-signature verification also passed.

**Download status:** the macOS ZIP has not yet been uploaded. Check the [Releases page](https://github.com/ElnathanCoding/RETINA-Releases/releases) for the preview asset when published.

Prepared and verified asset: `RETINA_MACOS_ARM64_PREVIEW.zip`.

SHA-256: `7d1b45b3e329c0437c96f57faf1c2f1a1ed2fc75e721580de654bc4afbfc3ea8`

The ZIP passed archive-integrity verification, and all five packaged model SHA-256 hashes match the original frozen models. Verify a downloaded copy using `shasum -a 256 RETINA_MACOS_ARM64_PREVIEW.zip`.

Extract the ZIP and open `RETINA.app` on an Apple Silicon Mac. The build is locally signed; Developer ID signing and notarization have not been established. Intel Mac support, real-fundus prediction parity, offline end-to-end operation, GUI responsiveness, and clinical validation on macOS remain unverified. This preview is for research and educational testing, not clinical diagnosis.

The Windows and Android downloads are unchanged.

## Final release identities

### Android
- File: `RETINA_ANDROID_FINAL.apk`
- SHA-256: `C4DCA6AB7D7A956C6E122850FDA19A635CA8C9A3CF3647CC5AE60587B40ACCF9`

### Windows
- File: `RETINA_WINDOWS_FINAL.zip`
- SHA-256: `1B7450B5C91D6A1D99041970094510957AF7EA2F8C3DC23C65EED62B6045402E`

## Installation

### Android
1. Download `RETINA_ANDROID_FINAL.apk`.
2. Open the APK on the Android device.
3. If Android asks for permission to install from the browser/file manager, allow that source.
4. Complete installation and launch RETINA.

Because the APK is distributed outside Google Play, Android may show a sideloading/security warning.

### Windows
1. Download `RETINA_WINDOWS_FINAL.zip`.
2. Extract the entire ZIP to a folder.
3. Keep all packaged DLL/runtime files together with the executable.
4. Launch the RETINA Windows application from the extracted folder.

## Verify downloads

Windows PowerShell:

```powershell
Get-FileHash .\RETINA_ANDROID_FINAL.apk -Algorithm SHA256
Get-FileHash .\RETINA_WINDOWS_FINAL.zip -Algorithm SHA256
```

Compare the results with the SHA-256 values above.

## Research-use notice

RETINA is a **research and educational prototype**. Its AI-assisted output is **not an independent clinical diagnosis** and must not replace professional retinal examination, clinical judgment, or consultation with a qualified eye-care professional.

## Privacy and source-code access

The released applications are designed for offline inference. Public access to this repository provides the packaged applications only and does **not** provide access to the private RETINA development repository or source code.

## Redistribution

The packaged Android and Windows builds may be shared for research/educational demonstration together with the research-use notice above.

---

**Project:** RETINA — Diabetic Retinopathy AI Research Prototype
