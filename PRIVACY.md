# Privacy Policy

**Updated:** 2026-12-24 (v1.4.1)

## Overview

Beleznik runs locally on your Android device. It does not require user accounts, cloud note sync, advertising, or third-party analytics. All notes, checklists, tables, sketches, attached images, folders, tags, and planner tasks remain strictly inside private app storage on your phone.

## Local storage, permissions, and hardening

- **Isolated local database:** Notes, folders, tags, attachments, full-text search index (FTS5), and planner tasks are stored in a local ACID SQLite database (`WAL`, `foreign_keys=ON`, `PRAGMA secure_delete=ON` so deleted records are physically zeroed).
- **No cloud auto-backup:** Android Auto Backup (`android:allowBackup="false"`) and cloud/device-to-device data extraction rules are disabled.
- **Image sanitization:** Photos added from the gallery, shared via Android Share Sheet, or imported from external documents are read via scoped `content://` URIs only, scaled to ≤2048 px, and re-encoded with randomized UUID filenames so EXIF and GPS metadata are stripped before saving.
- **Local import & encrypted backups:** Importing notes (`.docx`, `.txt`, `.md`, `.html`, Evernote `.enex`, Google Keep `.json`/`.zip`), exporting notes (PDF, Markdown, HTML, plain text), and creating/restoring portable `.beleznik` backups happen 100% locally on the device, through Android's Storage Access Framework or Share Sheet (no broad storage permissions). Password-protected backups use `PBKDF2WithHmacSHA256` (600,000 iterations) and `AES-256-GCM`.
- **Screen protection (`FLAG_SECURE`):** An optional privacy toggle in Settings blocks screenshots, screen recording, and note previews in the system Recents switcher.
- **Local reminders:** Exact scheduled task reminders run locally through Android `AlarmManager` and `BootReceiver` without any push-notification server.
- **Permissions:** `INTERNET` (update checks and downloads), `REQUEST_INSTALL_PACKAGES` (opening the system installer for an update started by you), `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, and `SCHEDULE_EXACT_ALARM` (task reminders).

## Network access and 100% offline mode

Beleznik works fully offline. An in-app toggle in Settings lets you disable automatic update checks completely so zero background network requests are made.

Network traffic is limited to update checks, which run automatically when enabled or when started manually, and update downloads that you start:

1. **Update checks:** The app contacts a private HTTPS endpoint hosted on Cloudflare (`usesCleartextTraffic="false"`) and sends a randomly generated per-install ID (resettable at any time in Settings), platform, app version, device model, and launch count. The server stores these values together with the first and last check time and the number of active days.
2. **Update downloads:** A new version is downloaded from the same endpoint only after you tap *Ažuriraj* (Update). The request carries the same install ID, and the server records the downloaded version and time.

The server sees the IP address of each request, as with any internet connection. For update checks it uses the address to limit the request rate and stores it for that purpose only as a keyed hash.

Beleznik never sends your notes, tasks, images, or other content to any server. Content leaves the app only when you export or share it yourself.

## How updates are installed

- The downloaded file is kept in the private app cache and checked against the announced SHA-256. If the check fails, the file is deleted and is not installed.
- Beleznik uses `REQUEST_INSTALL_PACKAGES` only to open the Android system installer with that verified file. Before the first update, Android asks you to allow installing apps from Beleznik. You can withdraw this permission in Android settings at any time.
- There is no hidden or silent installation. Every update must be confirmed in the Android system dialog.
- Leftover update files are deleted from the app cache.

## Legal compliance (Serbia ZZPL & EU GDPR)

Because all notes, tasks, and images stay exclusively on the user's device, and only the technical data listed above is processed for updates, Beleznik adheres to data minimization and privacy-by-design principles under the Law on Personal Data Protection of the Republic of Serbia (ZZPL) and the EU General Data Protection Regulation (GDPR).

## Deleting data

You can permanently empty the 30-day trash or reset your local installation ID directly inside Settings. Resetting the ID breaks the link with later update checks but does not delete the technical record already stored on the update server. Uninstalling Beleznik permanently removes its local SQLite database, preferences, sketches, and image attachments.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
