# Privacy Policy

**Updated:** 2026-12-17

## Overview

Beleznik runs locally on your Android device. It does not require user accounts, cloud note sync, advertising, or third-party analytics. All notes, checklists, tables, sketches, attached images, folders, tags, and planner tasks remain strictly inside private app storage on your phone.

## Local storage, permissions, and hardening

- **Isolated local database:** Notes, folders, tags, attachments, full-text search index (FTS5), and planner tasks are stored in a local ACID SQLite database (`WAL`, `foreign_keys=ON`, `PRAGMA secure_delete=ON` so deleted records are physically zeroed).
- **No cloud auto-backup:** Android Auto Backup (`android:allowBackup="false"`) and cloud/device-to-device data extraction rules are disabled.
- **Image sanitization:** Photos added from the gallery, shared via Android Share Sheet, or imported from external documents are read via scoped `content://` URIs only, scaled to ≤2048 px, and re-encoded with randomized UUID filenames so EXIF and GPS metadata are stripped before saving.
- **Local import & encrypted backups:** Importing notes (`.docx`, `.txt`, `.md`, `.html`, Google Keep `.json`/`.zip`) and creating/restoring portable `.beleznik` backups happen 100% locally via Android's Storage Access Framework (no broad storage permissions). Password-protected backups use `PBKDF2WithHmacSHA256` (200,000 iterations) and `AES-256-GCM`.
- **Screen protection (`FLAG_SECURE`):** An optional privacy toggle in Settings blocks screenshots, screen recording, and note previews in the system Recents switcher.
- **Local reminders:** Exact scheduled task reminders run locally through Android `AlarmManager` and `BootReceiver` without any push-notification server.

## Network access and 100% offline mode

Beleznik works fully offline. An in-app toggle in Settings lets you disable automatic update checks completely so zero background network requests are made.

When enabled (or when manually checking for updates), network traffic is limited to:

1. **Release announcements:** Checks a self-hosted HTTPS endpoint (`usesCleartextTraffic="false"`) using only a randomly generated per-install ID (resettable at any time in Settings), app version, device model, and launch count to check if a newer version is available. Beleznik does not request `REQUEST_INSTALL_PACKAGES` and never downloads or installs packages in the background. No note, task, image, or personal data is ever transmitted.

## Legal compliance (Serbia ZZPL & EU GDPR)

Because all personal content stays exclusively on the user's device and is never collected or processed on external servers, Beleznik adheres to data minimization and privacy-by-design principles under the Law on Personal Data Protection of the Republic of Serbia (ZZPL) and the EU General Data Protection Regulation (GDPR).

## Deleting data

You can permanently empty the 30-day trash or reset your local installation ID directly inside Settings. Uninstalling Beleznik permanently removes its local SQLite database, preferences, sketches, and image attachments.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
