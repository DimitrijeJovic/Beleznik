<p align="center">
  <img src="screenshots/icon.png" alt="Beleznik" width="80" />
</p>

<h1 align="center">Beleznik</h1>

<p align="center">
  An offline-first native Android notes app and daily 00:00–24:00 planner with rich block editing, 10 note view styles, finger sketching, and zero ads or cloud lock-in.
</p>

> **Showcase repository.** Source code, compiled binaries, and private backend services are not published.

## Why I built it

I wanted a fast, private Android notebook and daily planner that combines rich Samsung-style block notes, customizable card layouts, and a real 24-hour day-schedule timeline without forcing a cloud account, ads, or subscriptions. Everything — FTS5 search, images, sketches, PDF export, recurring tasks, and exact reminders — runs locally on the device.

Beleznik is built natively in Kotlin and Jetpack Compose (`arm64-v8a` + `armeabi-v7a`, ~4.69 MB universal signed release APK) for smooth 60/120 Hz daily use as the fourth app in my personal Android suite alongside [Roknik](https://github.com/DimitrijeJovic/Roknik), [Trošnik](https://github.com/DimitrijeJovic/Trosnik), and [Zvuknik](https://github.com/DimitrijeJovic/Zvuknik).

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

- **10 note view styles and 8 sticky fasteners:** Defaults to clean *Pastel Masonry*, with instant switching across *Editorial Aura*, *Sticky Board*, *Index Cards*, *Washi Zen*, *Magazine*, *Timeline Journal*, *Binder Notebooks*, *Polaroid Wall*, and an optional *Chalkboard* view (with a 45° mitered wood frame and live sticky editor), plus 8 fastener styles (*Adhesive Tape*, *Paperclip*, *Pushpin*, *Washi Tape*, *Magnet*, *Clothespin*, *Staple*, *Corner Strips*).
- **Rich block editor, Reading Mode lock, and finger sketching:** Supports headings (`P / H1 / H2`), bold, italic, underline, strikethrough, text alignment, interactive checklists (with optional auto-sink for completed items), bulleted and numbered lists, quotes, code blocks, dividers, interactive tables, 4 paper templates (*Plain*, *Ruled*, *Grid*, *Dotted*), 4 text sizes, a full HSL + HEX custom color picker for notes/text/highlights, one-tap **Read-Only lock mode** (persisted per note to prevent accidental edits and hide the keyboard/toolbar while reading), 50-step Undo/Redo, in-note search, word count, **PDF export**, and an integrated **finger-drawing canvas** (pen, highlighter, eraser, 3 stroke widths, custom colors, PNG save).
- **Diacritic-insensitive FTS5 search, compact folder/tag bar, multi-select, and 30-day trash:** Bundled SQLite FTS5 (`unicode61 remove_diacritics 2`) matches Serbian Latin text with or without diacritics in milliseconds, paired with a consistent single-row folder tab bar with an anchored expandable `# Tagovi` filter pill (showing active filter counts) across note views, long-press multi-select across all 10 view styles (select all, bulk folder move, bulk color change, bulk pin, and trash with undo), gallery photo attachments (EXIF/GPS stripped, full-screen pinch-zoom viewer), and recoverable 30-day trash.
- **00:00–24:00 Day Schedule Planner + Sticky Stack mode:** Monthly expandable grid with multi-color task rings, swipeable week strip (`Mon–Sun`), and horizontal day-to-day `HorizontalPager` over a 24-hour vertical schedule with all-day strip, overlap-aware colored `start–end` blocks, tap-to-add on empty hours, and a live `now-line` rendered behind task cards so text is never obscured. Includes a quick digital time picker (`HH : MM`) that automatically advances focus from hours to minutes, plus an optional *Sticky Stack* card-pile view with drag-to-reorder and 3D peel completion.
- **Note ↔ Planner bridge and local reminders:** Send any note or individual checklist item directly into the Planner with a persistent link back to the source note. Recurring schedules (*Once*, *Daily*, *Weekdays*, *Weekly*), unfinished-task rollover banner, and exact `AlarmManager` notifications restored across reboots via `BootReceiver`.
- **Multi-vendor note import, Share Sheet, and AES-256-GCM local backups:** Bulk-import notes via Android's Storage Access Framework (single files or entire folders, no broad storage permissions) from **Samsung Notes** (`.docx` preserving headings, styling, tables, and embedded images/S-Pen sketches, plus `.txt`), **Xiaomi/HyperOS**, **Huawei/Honor** (`.txt`/`.html`), **OnePlus**, **Markdown** (`.md`), and **Google Keep** (`.json`/`.zip` Takeout archives) with duplicate skipping and optional `Uvezeno` folder grouping. Also integrates with the system **Share Sheet** (`ACTION_SEND` / `ACTION_SEND_MULTIPLE`) and includes portable `.beleznik` full-database backups (notes, folders, tags, images, and Planner) with optional password-based **AES-256-GCM** encryption (`PBKDF2WithHmacSHA256`, 200k iterations) and safe merge/replace restore.
- **Privacy controls and lightweight version checks:** Optional `FLAG_SECURE` screen protection, one-tap 100% offline mode toggle, resettable random install ID, ZZPL Serbia & EU GDPR privacy documentation, minimal permissions (zero `REQUEST_INSTALL_PACKAGES` and zero in-app binary installers), and optional release-announcement checks via a private Cloudflare Worker/D1 endpoint.

## Architecture and security

- **Native Kotlin and Jetpack Compose:** Layered architecture separating UI (`ui/notes`, `ui/planner`, `ui/settings`), domain logic (`domain/model`, `domain/usecase`), local SQLite DAOs, reminder scheduling (`reminders/`), and OTA integrity checks (`update/`). Editor state uses Compose snapshot state for zero-latency typing with `isDirty`-guarded debounced autosave.
- **Bundled ACID SQLite + FTS5:** Single-connection WAL database (`androidx.sqlite:sqlite-bundled`) with forward schema migrations (`v1 → v3`), `foreign_keys=ON`, `PRAGMA secure_delete=ON`, parameterized queries, and quoted-prefix FTS query sanitization.
- **Privacy and hardening:** `android:allowBackup="false"`, `usesCleartextTraffic="false"`, EXIF/GPS-stripped gallery & imported attachments with UUID filenames, Zip Slip / Zip Bomb & XXE guards on archive imports, AES-256-GCM authenticated backup encryption, `FLAG_IMMUTABLE` pending intents, bounded HTTP reads, minimal permission footprint (no `REQUEST_INSTALL_PACKAGES`), R8 code and resource shrinking (with readable symbol names kept via `-dontobfuscate`), and universal ARM support (`arm64-v8a` + `armeabi-v7a`, ~4.69 MB release APK).
- **Automated verification:** Covered by **89 JUnit 4 tests** spanning FTS5 search sanitization, block codec serialization, database migrations, note-task linking, recurrence/rollover math, reminder scheduling, digital time-input reduction, multi-format note parsers (`.txt`, `.md`, `.html`, `.docx`, Google Keep), Zip-Slip/Zip-Bomb/XXE defenses, AES-256-GCM backup encryption/restore, and OTA SHA-256 verification, alongside a zero-warning Kotlin release build.

## Stack and tools

| Layer | Technologies |
|---|---|
| Language & UI | Kotlin, Jetpack Compose (Material 3), Coroutines, StateFlow |
| Local database & search | `androidx.sqlite:sqlite-bundled` (SQLite ACID, WAL, FTS5, `secure_delete=ON`, `v1`–`v3` migrations) |
| Media & export | Coil 2, Android Photo Picker, `PdfDocument`, `FileProvider` |
| Scheduling & notifications | `AlarmManager`, `NotificationCompat`, `BootReceiver` |
| Private release pipeline | Cloudflare Workers, Cloudflare R2, Cloudflare D1, automated PowerShell release script |
| Quality & testing | JUnit 4 (89 automated unit & SQLite tests), Android Lint, R8 release shrinking |

## Privacy

Beleznik stores all notes, images, sketches, and tasks locally and never requires an account. Full details on local storage, permissions, ZZPL/GDPR alignment, and optional private update checks are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE).
