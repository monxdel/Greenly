<p align="center">
  <img src=".github/assets/banner-en.png" alt="Greenly — voice calls with friends" width="100%">
</p>

<p align="center">
  <a href="https://github.com/EXTERNALLY/Greenly/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/EXTERNALLY/Greenly?include_prereleases&label=release&color=2f6fe8&style=flat-square"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-2f6fe8?style=flat-square&logo=android&logoColor=white">
  <a href="https://github.com/EXTERNALLY/Greenly/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/EXTERNALLY/Greenly/total?label=downloads&color=2f6fe8&style=flat-square"></a>
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-f0a020?style=flat-square">
</p>

<p align="center">
  <a href="README.md">Русский</a> · <b>English</b>
</p>

Greenly is an app for voice calls with friends. Your voice is encrypted on the phones themselves and goes straight from one person to the other, so the server never hears it. It works over Wi-Fi and mobile data. There are no ads, no trackers and no paid features.

<p align="center">
  <a href="https://github.com/EXTERNALLY/Greenly/releases/latest/download/Greenly.apk"><img alt="Download APK" src=".github/assets/download-en.png" height="64"></a>
</p>

<table>
  <tr>
    <td width="25%"><img src=".github/assets/screenshots/friends-en.png" alt="Friends"></td>
    <td width="25%"><img src=".github/assets/screenshots/profile-en.png" alt="Profile"></td>
    <td width="25%"><img src=".github/assets/screenshots/call-en.png" alt="Call"></td>
    <td width="25%"><img src=".github/assets/screenshots/glass-en.png" alt="Liquid Glass theme"></td>
  </tr>
  <tr>
    <td align="center"><sub>Friends and presence</sub></td>
    <td align="center"><sub>Profile with banner and music</sub></td>
    <td align="center"><sub>End-to-end encrypted call</sub></td>
    <td align="center"><sub>Liquid Glass theme</sub></td>
  </tr>
</table>

## Features

**Calls**
- One-to-one calls and group calls with up to 8 people.
- Voice goes directly between phones with end-to-end encryption. A security code on the call screen lets you confirm that nobody is in the middle.
- Works over Wi-Fi and mobile data. When there is no direct path, encrypted packets are relayed through the server, which cannot decrypt them.
- Incoming calls ring even when the app is in the background. You can choose the ringtone and turn on vibration.

**Profile**
- Display name, unique username, photo with a frame, banner (photo, GIF or video), bio and a username font.
- Profile music: a track clip with its cover.
- People can be found by their full username. Friend requests, blocking and reporting.

**Security**
- Sign in with a code sent by email, no phone number needed.
- Optional password, two-step verification (TOTP) and backup codes.
- Device check with Android Key Attestation: bots and emulators get a limited mode.
- Explicit images are detected on the phone itself, before anything is uploaded.
- A list of signed-in devices, any of which can be signed out remotely.

**Look and feel**
- Light and dark themes, eight accent colours and the Liquid Glass theme.
- Ten interface languages: Russian, English, Ukrainian, Belarusian, Kazakh, German, Spanish, French, Turkish and Portuguese.
- The same look on every phone brand: fonts and emoji ship inside the app.

## Installation

1. Download [`Greenly.apk`](https://github.com/EXTERNALLY/Greenly/releases/latest/download/Greenly.apk) from the [latest release](https://github.com/EXTERNALLY/Greenly/releases/latest).
2. Open the file on your phone. If Android asks, allow installs from this source.
3. Sign in with the code from your email and pick a username.

New versions install over the old one without losing anything. When an update is out, the app offers to install it.

**Requirements:** Android 8.0 or newer, about 150 MB of free space, Wi-Fi or mobile data.

## Verifying the download

Every Greenly build is signed with the same key. Before installing, you can confirm that the file has not been tampered with.

**Checksum.** The SHA-256 hash of every file is published in `SHA256SUMS.txt` next to the APK on the release page.

```bash
sha256sum -c SHA256SUMS.txt
```

**Signing certificate.** This Android SDK command prints the SHA-256 of the signing certificate:

```bash
apksigner verify --print-certs Greenly.apk
```

The value must match this one:

```
d29640817f1f31439faf1ce09259a58aa76e0c6ddd4cb1240579671159575c6c
```

Android checks the signature too: an update signed with a different key will not install over the existing app.

## Privacy

The server stores only account data: your profile, friends and notifications. Call content is never recorded and no call history is kept. See the [Privacy Policy](https://externally.github.io/Greenly/legal/privacy.en.html) for details.

## Support

- **Bugs and suggestions:** open an [issue](https://github.com/EXTERNALLY/Greenly/issues/new/choose) using one of the templates.
- **Account questions and access recovery:** email [GreenlySupport@gmail.com](mailto:GreenlySupport@gmail.com) from the address linked to your account.
- **Security vulnerabilities:** email only, never in public issues. See [SECURITY.md](SECURITY.md).

## Legal

[Terms of Service](https://externally.github.io/Greenly/legal/terms.en.html) · [Privacy Policy](https://externally.github.io/Greenly/legal/privacy.en.html) · [License](LICENSE) · [Changelog](CHANGELOG.md)

Greenly is proprietary software. This repository hosts releases, documentation and the issue tracker; the source code is not published.

<sub>© 2026 Greenly. All rights reserved. Android is a trademark of Google LLC.</sub>
