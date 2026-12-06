# NCM

**A new way to compress and encrypt your files — for Android and Windows.**
High-ratio context-mixing compression, locked with modern authenticated encryption. Runs fully offline — no account, no internet, no tracking.

NCM packs your files small and locks them with serious, modern cryptography. Compression runs on **NCM V3 — "Context Mixing"**, an engine that adapts to your data for a high ratio. Protection uses **Argon2id** key-stretching and **XChaCha20-Poly1305** authenticated encryption — the same class of cryptography trusted for sensitive data — plus optional extra layers like fragment scattering and owner-controlled key destruction. A protected archive can't be opened without your password, and any tampering is detected. Every byte comes back exactly as it was.

*Developed by KMJM.*

---

## Features

- **Lossless compression** — files come back byte-for-byte identical.
- **Five size modes** — Automatic, Maximum, Balanced, Fast and Maximum Speed.
- **Optional password protection** — Argon2id + XChaCha20-Poly1305 authenticated encryption. File names are hidden too.
- **Recovery keys** — an optional spare key in case you forget the password.
- **Repair protection** — optional parity that can fix small damage to an archive.
- **Tamper-evident** — any change to a protected archive is detected; damaged data is never restored.
- **Works completely offline** — the app has no internet permission and your files never leave your device.
- **Modern UI** — One UI-inspired design, light/dark themes, colour themes and haptics (Android).

> NCM archives use the `.ncm` format. To open one, the other person also needs NCM.

---

## Download

Get the latest builds from the [**Releases**](../../releases) page:

| Platform | File | Works on |
|---|---|---|
| Android | `NCM-3.0.0.apk` | Android 8.0 (Oreo) and newer, 64-bit (arm64 or x86_64) |
| Windows | `NCM-3.0.0-Windows.exe` | Windows 10 and 11, 64-bit |

---

## Install

### Android

NCM is distributed as an APK (not on the Play Store yet), so you install it manually:

1. Download `NCM-3.0.0.apk` from the Releases page.
2. Open it. Android will ask to allow installing from this source — tap **Settings**, turn on **Allow from this source**, then go back and tap **Install**.
3. If Play Protect shows a warning for an app installed outside the Play Store, choose **Install anyway**.
4. Open NCM and follow the short welcome guide.

### Windows

1. Download `NCM-3.0.0-Windows.exe`.
2. Double-click it. There is nothing to install — it runs as-is.
3. The first time, Windows SmartScreen may say *"Windows protected your PC"* because the app is not signed with a paid code-signing certificate. Click **More info → Run anyway**.

No runtime, framework or extra download is needed on either platform.

---

## What you need

- **To use the app:** just a supported phone or PC (see the table above). Nothing else.
- **To build it yourself:** see below.

---

## How it works (security)

NCM uses only standard, well-reviewed cryptography — nothing home-made:

- **Argon2id** (RFC 9106) turns your password into a key. This is deliberately slow to make password guessing expensive.
- **XChaCha20-Poly1305** encrypts and authenticates the data, file names and manifest.
- Each archive has its own random key, which is wrapped by your password. **NCM never stores your password or a copy of the key.**

This means a protected archive stays safe even if someone has the app's full source code — only the password opens it. **If you forget the password, the archive cannot be recovered by anyone.** Use a long password, and keep a recovery key if you want a backup.

---

## Build from source

The engine is written in Rust (`core/`, `cli/`, `ffi/`); the Android app is Kotlin + Jetpack Compose (`android/`); the Windows app is Rust + egui (`desktop/`).

### Android

```bash
# Requirements: Android SDK (platform 35, build-tools 35.0.0), NDK 27.x, JDK 17 or 21, Rust
rustup target add aarch64-linux-android x86_64-linux-android
cargo install cargo-ndk

cd android
./build_native.sh                      # builds libncm.so for both ABIs
./gradlew assembleRelease              # needs android/keystore.properties (see docs/ANDROID_BUILD.md)
# output: android/app/build/outputs/apk/release/app-release.apk
```

### Windows

```bash
# From Windows (Rust, MSVC toolchain):
cargo build --release -p ncm-desktop

# Or cross-compile from Linux:
sudo apt-get install -y mingw-w64
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu -p ncm-desktop
# output: target/.../release/NCM.exe
```

More detail: [`docs/ANDROID_BUILD.md`](docs/ANDROID_BUILD.md) and [`docs/DESKTOP_BUILD.md`](docs/DESKTOP_BUILD.md).

---

## Privacy

NCM requests no internet permission and collects nothing. On Android it uses the Storage Access Framework, so it only ever sees the files you pick — it has no broad storage access.

---

## Licence

© 2026 KMJM. All rights reserved.

The source is published so you can read it, check how the cryptography works, and build it for your own use. It is **not** licensed for redistribution or reuse in other products without permission. The app binaries are free to use.

> If you would rather allow open reuse, replace this section with an open-source licence
> (for example MIT or GPL-3.0) and add a matching `LICENSE` file. Note that permissive
> licences like MIT let anyone legally clone and rebrand the app.

---

## Disclaimer

NCM is provided "as is", without warranty of any kind. You are responsible for keeping your passwords and recovery keys safe. A lost password means a lost archive.
