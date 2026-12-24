<p align="center">
  <img src="screenshots/icon.png" alt="Beleznik" width="80" />
</p>

<h1 align="center">Beleznik</h1>

<p align="center">
  An offline-first native Android notes app and daily 00:00–24:00 planner with rich block editing, 11 note view styles, finger sketching, and zero ads or cloud lock-in.
</p>

> **Showcase repository.** Source code, compiled binaries, and private backend services are not published.

## Why I built it

I wanted a fast, private Android notebook and daily planner that combines rich Samsung-style block notes, customizable card layouts, and a real 24-hour day-schedule timeline without forcing a cloud account, ads, or subscriptions. Everything — FTS5 search, images, sketches, multi-format export, recurring tasks, and exact reminders — runs locally on the device.

Beleznik is built natively in Kotlin and Jetpack Compose (`arm64-v8a` + `armeabi-v7a`, ~4.88 MB universal signed release APK) for smooth 60/120 Hz daily use as the fourth app in my personal Android suite alongside [Roknik](https://github.com/DimitrijeJovic/Roknik), [Trošnik](https://github.com/DimitrijeJovic/Trosnik), and [Zvuknik](https://github.com/DimitrijeJovic/Zvuknik).

## Preview

Every preview below uses synthetic sample notes and tasks with an embedded diagonal watermark. Images are published for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/mobile-notes.png" alt="Notes overview in default Pastel Masonry layout" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-sticky-board.png" alt="Sticky Board view with taped pastel notes and folded corners" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-editor.png" alt="Rich block editor with floating formatting toolbar" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-planner.png" alt="00:00 to 24:00 daily schedule planner with week strip and live time indicator" width="210" />
</p>

## Key features

- **11 note view styles and 8 sticky fasteners:** Defaults to clean *Pastel Masonry*, with a style picker that previews each view on the user's own notes. The other styles are *Swiss Bento*, *Compact Pro*, *Daily Stream*, *Sticky Board*, *Polaroid Wall*, *Binder Notebooks*, *Editorial Aura*, *Washi Zen*, *Magazine*, and an optional *Chalkboard* view (with a 45° mitered wood frame and live sticky editor), plus 8 fastener styles (*Adhesive Tape*, *Paperclip*, *Pushpin*, *Washi Tape*, *Magnet*, *Clothespin*, *Staple*, *Corner Strips*).
- **Rich block editor, Reading Mode lock, and finger sketching:** Supports headings (`P / H1 / H2`), bold, italic, underline, strikethrough, text alignment, interactive checklists (with optional auto-sink for completed items), bulleted and numbered lists, quotes, code blocks, dividers, interactive tables, 4 paper templates (*Plain*, *Ruled*, *Grid*, *Dotted*), 4 text sizes, a full HSL + HEX custom color picker for notes/text/highlights, one-tap **Read-Only lock mode** (persisted per note to prevent accidental edits and hide the keyboard/toolbar while reading), 50-step Undo/Redo, in-note search, word count, and an integrated **finger-drawing canvas** (pen, highlighter, eraser, 3 stroke widths, custom colors, PNG save).
- **Diacritic-insensitive FTS5 search, filters, multi-select, and 30-day trash:** Bundled SQLite FTS5 (`unicode61 remove_diacritics 2`) matches Serbian Latin text with or without diacritics in milliseconds, paired with a consistent single-row folder tab bar with an anchored expandable `# Tagovi` filter pill (showing active filter counts) across note views, combinable filters (*Pinned*, *Checklists*, *With images*, *Read-only*), quick actions on a long press of the `+` button, long-press multi-select across all 11 view styles (select all, bulk folder move, bulk color change, bulk pin, and trash with undo), gallery photo attachments (EXIF/GPS stripped, full-screen pinch-zoom viewer), and recoverable 30-day trash.
- **00:00–24:00 Day Schedule Planner + Sticky Stack mode:** Monthly expandable grid with multi-color task rings, swipeable week strip (`Mon–Sun`), a compact landscape layout, and horizontal day-to-day `HorizontalPager` over a 24-hour vertical schedule with all-day strip, overlap-aware colored `start–end` blocks, tap-to-add on empty hours, and a live `now-line` rendered behind task cards so text is never obscured. Includes a quick digital time picker (`HH : MM`) that automatically advances focus from hours to minutes, plus an optional *Sticky Stack* card-pile view with drag-to-reorder and 3D peel completion.
- **Note ↔ Planner bridge and local reminders:** Send any note or individual checklist item directly into the Planner with a persistent link back to the source note. Recurring schedules (*Once*, *Daily*, *Weekdays*, *Weekly*), unfinished-task rollover banner, and exact `AlarmManager` notifications restored across reboots via `BootReceiver`.
- **Multi-vendor note import and export, Share Sheet, and AES-256-GCM local backups:** Bulk-import notes via Android's Storage Access Framework (single files or entire folders, no broad storage permissions) from **Samsung Notes** (`.docx` preserving headings, styling, tables, and embedded images/S-Pen sketches, plus `.txt`), **Xiaomi/HyperOS**, **Huawei/Honor** (`.txt`/`.html`), **OnePlus**, **Google Keep** (`.json`/`.zip` Takeout archives), **Evernote** (`.enex`), **Obsidian and Markdown** (`.md`, `.zip`, YAML front matter), and **HTML**, with duplicate skipping and optional `Uvezeno` folder grouping. Exports notes to **PDF** (with images and formatting), **Markdown**, **HTML**, and plain text, including a full Markdown `.zip` of all notes. Also integrates with the system **Share Sheet** (`ACTION_SEND` / `ACTION_SEND_MULTIPLE`) and includes portable `.beleznik` full-database backups (notes, folders, tags, images, and Planner) with optional password-based **AES-256-GCM** encryption (`PBKDF2WithHmacSHA256`, 600k iterations) and safe merge/replace restore. Backups made since v1.4.0 do not open in older versions, while older backups still restore.
- **One-tap in-app updates:** Nothing is downloaded until the user taps *Ažuriraj* (Update). The app then downloads the new version over HTTPS from a private Cloudflare Worker, shows progress, verifies the file against the announced SHA-256, and opens the Android system installer. A file that fails the check is deleted and never reaches the installer. There is no hidden or silent installation, because Android asks for confirmation every time and, before the first update, for permission to install apps from Beleznik (`REQUEST_INSTALL_PACKAGES`).
- **Privacy controls:** Optional `FLAG_SECURE` screen protection, one-tap 100% offline mode toggle, resettable random install ID, ZZPL Serbia & EU GDPR privacy documentation, and automatic update checks that can be turned off.

## Architecture and security

- **Native Kotlin and Jetpack Compose:** Layered architecture separating UI (`ui/notes`, `ui/planner`, `ui/settings`), domain logic (`domain/model`, `domain/usecase`), local SQLite DAOs, reminder scheduling (`reminders/`), and OTA integrity checks (`update/`). Editor state uses Compose snapshot state for zero-latency typing with `isDirty`-guarded debounced autosave.
- **Bundled ACID SQLite + FTS5:** Single-connection WAL database (`androidx.sqlite:sqlite-bundled`) with forward schema migrations (`v1 → v3`), `foreign_keys=ON`, `PRAGMA secure_delete=ON`, parameterized queries, and quoted-prefix FTS query sanitization.
- **Privacy and hardening:** `android:allowBackup="false"`, `usesCleartextTraffic="false"`, EXIF/GPS-stripped gallery & imported attachments with UUID filenames, Zip Slip / Zip Bomb & XXE guards on archive imports, AES-256-GCM authenticated backup encryption, `FLAG_IMMUTABLE` pending intents, bounded HTTP reads, R8 code and resource shrinking (with readable symbol names kept via `-dontobfuscate`), and universal ARM support (`arm64-v8a` + `armeabi-v7a`, ~4.88 MB release APK).
- **Verified updates:** HTTPS only with no redirects, a download size limit, and a fail-closed SHA-256 check that runs after the download and again right before the installer opens. The APK is passed to the system installer through `FileProvider`, and leftover update files are removed from the app cache.
- **Permissions:** `INTERNET`, `REQUEST_INSTALL_PACKAGES` (only for updates started by the user), `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, and `SCHEDULE_EXACT_ALARM`. No storage, location, contacts, camera, or microphone access is requested.
- **Automated verification:** Covered by **273 JUnit 4 tests** spanning FTS5 search sanitization, block codec serialization, database migrations, note-task linking, recurrence/rollover math, reminder scheduling, digital time-input reduction, multi-format note parsers (`.txt`, `.md`, `.html`, `.docx`, `.enex`, Google Keep), export writers, Zip-Slip/Zip-Bomb/XXE defenses, AES-256-GCM backup encryption/restore, and the OTA download, SHA-256 verification, and install flow, alongside a zero-warning Kotlin release build.

## Stack and tools

| Layer | Technologies |
|---|---|
| Language & UI | Kotlin, Jetpack Compose (Material 3), Coroutines, StateFlow |
| Local database & search | `androidx.sqlite:sqlite-bundled` (SQLite ACID, WAL, FTS5, `secure_delete=ON`, `v1`–`v3` migrations) |
| Media & export | Coil 2, Android Photo Picker, `PdfDocument`, `FileProvider` |
| Scheduling & notifications | `AlarmManager`, `NotificationCompat`, `BootReceiver` |
| Private release pipeline | Cloudflare Workers, Cloudflare R2, Cloudflare D1, automated PowerShell release script |
| Quality & testing | JUnit 4 (273 automated unit & SQLite tests), Android Lint, R8 release shrinking |

## Privacy

Beleznik stores all notes, images, sketches, and tasks locally and never requires an account. Full details on local storage, permissions, ZZPL/GDPR alignment, update checks, and in-app updates are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE).
