# PugShift File Manager

A lightweight, ad-free file manager for Android phones and tablets. Browse files on your device, USB drives, SD cards, network shares and connected cloud storage from a single app.

[Русская версия](README.ru.md) · [Privacy policy](PRIVACY.md)

## Download

**Version 0.10.0** · Android 8.0 or later · APK 4.96 MiB

[Download APK](https://github.com/PugShiftLabs/Files/releases/download/v0.10.0/PS-Files-Mobile-0.10.0.apk) · [SHA-256 checksum](https://github.com/PugShiftLabs/Files/releases/download/v0.10.0/SHA256SUMS.txt)

Install the APK directly on your Android device. If Android asks, allow installation from the selected source. Existing signed installations can be updated without uninstalling the app.

## Features

### File management
- Internal storage, Android-mounted USB/OTG drives and SD cards, including multiple simultaneous external drives. PSFM appears in the Android USB storage app chooser.
- Quick access, recent files, customizable sidebar and persistent display names for connected storage and shortcuts.
- List and grid layouts, per-folder view preferences, search and sorting.
- Multi-selection by tap or drag, reverse drag to remove selections, and automatic scrolling while selecting.
- Copy, move, rename and delete on writable storage, with conflict handling, copy verification and progress reporting.

### Network and cloud storage
- SMB network shares with read/write access, subject to server permissions.
- Browse and download over SFTP, FTP, FTPS and HTTPS WebDAV (temporarily read-only).
- Connections to Yandex Disk, Dropbox, Mail.ru Cloud and Nextcloud (temporarily read-only).

### Media, documents and archives
- Multiple configurable galleries, including local, removable, network and cloud folders where supported. The app remembers gallery folders on removable storage and restores access when the drive is reconnected.
- Image viewer with swiping and zoom, video playback, and a compact audio player with seeking, track navigation, background playback and system media controls.
- PDF and text viewers, editing of supported small plain-text files on writable storage, improved read-only DOCX page and XLSX spreadsheet previews, ZIP browsing and extraction, and file information.

### Personalization and updates
- Adaptive phone and tablet interface, portrait and landscape layouts, light, dark and system themes.
- English and Russian localization, with automatic system language selection (English fallback for unsupported languages) or manual language selection.
- Automatic update checks at launch and manual checks via GitHub Releases, with verified downloads, explicit installation and no activation codes.
- No ads, mandatory account for local file management, or paid restrictions on file-management features.

## Screenshots

<p align="center">
  <img src="screenshots/01-dark-home.png" alt="Home and connected storage" width="235">
  <img src="screenshots/03-file-list.png" alt="File list and search" width="235">
  <img src="screenshots/05-photo-grid.png" alt="Photo and video grid" width="235">
</p>
<p align="center">
  <img src="screenshots/06-photo-viewer.png" alt="Photo viewer" width="235">
  <img src="screenshots/07-pdf.png" alt="PDF viewer" width="235">
  <img src="screenshots/08-clouds.png" alt="Cloud storage connections" width="235">
</p>
<p align="center">
  <img src="screenshots/11-network.png" alt="Network protocols" width="235">
</p>
<p align="center">
  <img src="screenshots/04-tablet-grid.png" alt="Tablet grid in landscape" width="440">
  <img src="screenshots/13-tablet-storage.png" alt="Tablet and SD storage" width="235">
</p>

## Current scope

Cloud storage and non-SMB network protocols are temporarily read-only in version 0.10.0. Copy to local/removable storage or a writable SMB share. USB media must use a file system supported by Android. Cloud connections are subject to each provider's policies. Mail.ru requires an app password and Nextcloud requires HTTPS. Office previews are simplified and do not guarantee original document layout. Media playback depends on the device and codec support.

This repository distributes application binaries and documentation. The original app source code is not published. Third-party components retain their respective licenses; [notices](https://github.com/PugShiftLabs/Files/releases/download/v0.10.0/THIRD-PARTY-NOTICES.zip) are available with the release and included in the APK.

## Feedback

Use **Settings → Feedback** to prepare an email draft or open [GitHub Issues](https://github.com/PugShiftLabs/Files/issues). You can also contact **pugshiftlabs@gmail.com**. Include the app version, device, Android version, steps to reproduce, and a redacted screenshot if helpful. Never include passwords, tokens or private files. Nothing is sent automatically.

© PugShift Labs. All rights reserved for original application code and artwork, except separately licensed third-party components.


### Authenticity

Download only from the [official GitHub releases](https://github.com/PugShiftLabs/Files/releases). The app checks its current signing certificate offline. This is a tamper warning, not a guarantee against modified copies, and does not require an Internet connection. See [VERIFY.md](VERIFY.md) for the APK hash, signer and verification steps. Terms of use: [TERMS.md](TERMS.md).
