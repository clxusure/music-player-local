# Lyra

A local music player for Windows and Android, made for me with Claude Code in my free time.
It plays the music already on your PC or phone, shows synced lyrics, and can tell Discord what you are listening to.

> The app interface is in **Spanish**. This README is in English.

**Current version:** 1.9.0 &nbsp;|&nbsp; **Platform:** Windows (WPF, .NET Framework 4.x) and Android 8+ &nbsp;|&nbsp; **License:** MIT

## Download

### Windows

1. Go to the [**Releases**](../../releases/latest) page and download `Lyra.exe` from the latest release.
2. Optional: check the file against the SHA-256 listed in the release notes:
   `certutil -hashfile Lyra.exe SHA256` in Command Prompt.
3. Double-click `Lyra.exe`. There is no installer, it is a single portable file.

Windows SmartScreen may warn about an "unknown publisher", because the file is not code-signed. Choose **More info > Run anyway** if you trust your copy.

### Android

1. On your phone or tablet (Android 8 or newer), download `Lyra.apk` from the same [**Releases**](../../releases/latest) page.
2. Open it. Android will ask you to allow installing apps from unknown sources.

The Android version has been tested on a virtual Android 13 device, not yet on a real phone.

## Features

- **Local library**: search the whole PC for music, pick a single folder, or drag a folder onto the window. Formats: `.mp3`, `.m4a`, `.aac`, `.wma`, `.wav`, `.flac`, `.ogg`, `.opus` (what plays depends on the codecs in your Windows version).
- **Browse by** Home, Songs, Artists, Albums and Recent, with a "most played" list and a greeting by time of day.
- **Search** and **sort** the library.
- **Playlists**: create, rename, delete, drag songs onto them, save the queue as a playlist.
- **Favorites** (heart button) and a **play queue** (play next, add to queue, clear, remove).
- **Shuffle** and **repeat** (off, this song, whole playlist).
- **Synced lyrics**: import `.lrc` or `.txt` files, add, change or remove a lyric per song, and follow the current line while the song plays. Lyrics can also be shown with the spinning disc view.
- **Cover art**: can look up song covers on iTunes.
- **Sleep timer**: pause after N minutes or when the current song ends.
- **Mini player** and an edge panel, plus a **tray icon**: Lyra keeps playing in the background when you close the window (use the tray icon to quit).
- **Discord Rich Presence**: show the song, artist and cover in your Discord status.
- **Library check**: songs deleted from the disk are removed from the library automatically.
- **Filename cleanup**: tidies song file names (for example, strips "SpotDown" site tags and stray spaces in brackets) and keeps a record of the renames.
- **Global shortcut** for the edge arrow: choose your own key combination (at least two of Ctrl, Alt, Shift or Win plus a key); it works even while Lyra is in the background.
- **Export / import** your whole collection as a `.lyra` file (music, lyrics, playlists and settings) to move it to another PC, or between PC and phone.
- Follows the Windows **light / dark** theme and only allows one open copy.

### Only on Android

- **Lock screen player** with cover, lyrics and controls; swipe up to unlock.
- **Home screen widgets**: player bar, player with lyrics, and cover.
- **Floating edge arrow** that opens a small player over other apps, with a quick settings button.
- Layouts for **phone and tablet**.

Tray icon, taskbar buttons and the keyboard shortcut are only on Windows.

More detail in [`docs/FEATURES.md`](docs/FEATURES.md).

## Discord setup (optional)

Since 1.9.0 there is nothing to set up: no application ID is needed. Turn it on or off in **Ajustes > Mostrar en Discord lo que escucho**.

- **Windows**: the Discord desktop app must be open. If it is closed, Lyra keeps retrying.
- **Android**: the Discord app must be installed and signed in on the same phone.

## Requirements

- Android version: Android 8 or newer.
- Windows version: Windows 10 or 11 (icons use the *Segoe Fluent Icons* font, with *Segoe MDL2 Assets* as fallback).
- .NET Framework 4.x, already included in Windows 10/11.
- Internet is only used for iTunes cover lookups and Discord status.

## Privacy

- Your library, playlists and settings stay on your device (on Windows, `biblioteca.json` and related files in your user profile).
- Cover lookup sends the song and artist name to the public iTunes Search API.
- Discord status sends the song info to the Discord app on the same device. The Android version does this with the Discord Social SDK.
- Lyra is a personal project, not affiliated with Discord or Apple.

## Repository layout

```
docs/        Feature notes
CHANGELOG.md Version history
(Lyra.exe and Lyra.apk are published on the Releases page)
LICENSE      MIT
```

## License

[MIT](LICENSE)
