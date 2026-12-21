# folio

![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-059669?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.14.0-1D4ED8?style=flat-square&logo=dart&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-Emerald%20%26%20Cobalt-059669?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Windows-1D4ED8?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-059669?style=flat-square)

> *An offline-first personal relationship and contact manager for Android and Windows Desktop—built for privacy, speed, and zero mandatory cloud.*

---

## Features

- **Offline-First SQLite Storage:** Store contacts (with nicknames, multiple phone numbers/emails, addresses, and label-driven work/academic context), outings, calendar events, gift ideas & gift history, recurring reminders, and local profile photos directly on your device—with zero required accounts or subscriptions.
- **Relationship Context & Insights:** Track interactions and milestones across a unified **Dashboard**, **Calendar**, **Outings**, **Reminders**, **Relationship Web**, **Random Contact** spotlight, and **Folio Wrapped** year-in-review summary, plus `.vcf` vCard 3.0 import/export.
- **2×2 Android Home Screen Widget:** View upcoming birthdays, milestones, and reminders right on your Android home screen with per-row profile deep-linking.
- **Material 3 Design:** Built for Android and Windows Desktop in an Emerald Green (`#059669`), White, and Cobalt Blue (`#1D4ED8`) Material 3 Light & Dark theme.

---

## Privacy-First Cross-Device Sync (`.foliosync`)

**folio** keeps your local SQLite database as the single source of truth while giving you two ways to sync between Android and Windows Desktop:

- **Offline Quick Share:** Export and transfer signed, SHA-256–verified `.foliosync` delta packages directly between your phone and PC (via Quick Share or local file sharing) with zero cloud involvement.
- **Optional Google Drive Backup (`appDataFolder`):** Choose **"Continue Offline"** on first launch, or sign in with Google anytime to back up **AES-256-GCM encrypted** `.foliosync` snapshots exclusively inside your personal Drive hidden `appDataFolder` using the least-privilege `https://www.googleapis.com/auth/drive.appdata` scope (**folio** cannot read or access any other Drive files).

### Three-Tier Merge Engine

Every `.foliosync` import and Drive sync runs atomically inside a three-tier merge pipeline:

- **Bucket A — Unchanged Skip:** Identical records are skipped automatically with zero duplicate prompts or noise.
- **Bucket B — Auto-Merge:** Exact normalized-name matches with non-conflicting or additive fields merge seamlessly.
- **Bucket C — Conflict Review:** True conflicting edits are surfaced cleanly for your explicit review.
- **Pre-Merge Recovery Backup:** Automatically creates a local SQLite recovery backup before committing any sync changes.

### SHA-256 Integrity & OAuth 2.0 PKCE

- `.foliosync` packages include compressed delta manifests verified by **SHA-256** integrity checksums and sender device signatures.
- Google Drive backups add client-side **AES-256-GCM** encryption (`FOLIO-GCM-1`) protected by a 32-byte recovery code.
- Windows Desktop sign-in uses your system browser with localhost loopback **OAuth 2.0 PKCE (`S256`)** verification.

---

## Security & Data Ownership

- **Zero Server Costs & Zero Telemetry:** No backend servers, no analytics trackers, and no third-party data collection.
- **Full Cloud Control:** Sign out or delete your remote Drive backup anytime from **Settings → Account & Cloud Backup** without touching your local SQLite database.
- **Isolated Credentials:** OAuth client credentials live exclusively in `lib/config/google_oauth_secrets.dart`, which is git-ignored so secrets are never committed to source control.

---

## Getting Started (Local Development)

### Prerequisites

- **Flutter SDK** (matching Dart `^3.14.0`)
- **Android Studio / Android SDK** (for Android builds)
- **Visual Studio with C++ Desktop Development tools** (for Windows Desktop builds)

### Clone & Install

```bash
git clone <your-repo-url>
cd folio
flutter pub get
```

### OAuth Setup (Optional for Google Drive Sync)

**folio** runs completely in offline mode without Google Drive credentials. Because `lib/config/google_oauth_secrets.dart` is excluded from Git, follow these steps before compiling:

1. *(Optional, for Drive Sync)* In Google Cloud Console, enable the **Google Drive API** and create an **Android** OAuth 2.0 Client ID (using your signing SHA-1) plus a **Desktop App** OAuth 2.0 Client ID restricted to the `https://www.googleapis.com/auth/drive.appdata` scope.
2. Create `lib/config/google_oauth_secrets.dart` locally (use placeholder strings if building for offline-only use):
   ```dart
   abstract final class GoogleOAuthSecrets {
     static const String driveAppDataScope =
         'https://www.googleapis.com/auth/drive.appdata';

     static const List<String> windowsOAuthScopes = <String>[
       driveAppDataScope,
       'openid',
       'email',
       'profile',
     ];

     static const String windowsClientId = '<YOUR_WINDOWS_CLIENT_ID>';
     static const String windowsClientSecret = '<YOUR_WINDOWS_CLIENT_SECRET>';
   }
   ```
3. Keep `lib/config/google_oauth_secrets.dart` untracked (already listed in `.gitignore`). On first launch, choose **"Continue Offline"** to skip cloud setup completely.

### Run Locally

```bash
# Windows Desktop
flutter run -d windows

# Android
flutter run -d android
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework & Language | Flutter / Dart (`^3.14.0`) |
| UI & Design System | Material 3 (`#059669` Emerald Green, `#FFFFFF` White, `#1D4ED8` Cobalt Blue) |
| Local Persistence | SQLite (`sqflite`, `sqflite_common_ffi`, `path_provider`) |
| Authentication & Token Storage | `google_sign_in`, OAuth 2.0 PKCE (`S256`) loopback, `flutter_secure_storage` |
| Cloud Backup & Sync | Google Drive REST API v3 (`appDataFolder` via `http`) |
| Integrity & Cryptography | Pure-Dart `SHA-256` checksums & `cryptography` (AES-256-GCM + sender signing) |

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
