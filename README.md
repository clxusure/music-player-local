# Lyra

A local music player for Windows, made for me with Claude Code in my free time.
It plays the music already on your PC, shows synced lyrics, and can tell Discord what you are listening to.

> The app interface is in **Spanish**. This README is in English.

**Current version:** 1.7.0 &nbsp;|&nbsp; **Platform:** Windows (WPF, .NET Framework 4.x) &nbsp;|&nbsp; **License:** MIT

## Download

1. Go to the [**Releases**](../../releases/latest) page and download `Lyra.exe` from the latest release (**v1.7.0**).
2. Optional: check the file against the SHA-256 listed in the release notes:
   `certutil -hashfile Lyra.exe SHA256` in Command Prompt.
3. Double-click `Lyra.exe`. There is no installer, it is a single portable file.

Windows SmartScreen may warn about an "unknown publisher", because the file is not code-signed. Choose **More info > Run anyway** if you trust your copy.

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
- **Export / import** your whole collection as a `.lyra` file (music, lyrics, playlists and settings) to move it to another PC.
- Follows the Windows **light / dark** theme and only allows one open copy.

More detail in [`docs/FEATURES.md`](docs/FEATURES.md).

## Discord setup (optional)

Discord needs an application ID, so Lyra asks for yours:

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and create a New Application (its name is what shows as "Listening to ...").
2. Copy the **Application ID** (17 to 20 digits).
3. In Lyra: **Ajustes > Mostrar en Discord lo que escucho**, paste the ID.

The Discord desktop app must be open. If it is closed, Lyra keeps retrying.

## Requirements

- Windows 10 or 11 (icons use the *Segoe Fluent Icons* font, with *Segoe MDL2 Assets* as fallback).
- .NET Framework 4.x, already included in Windows 10/11.
- Internet is only used for iTunes cover lookups and Discord status.

## Privacy

- Your library, playlists and settings stay on your PC (`biblioteca.json` and related files in your user profile).
- Cover lookup sends the song and artist name to the public iTunes Search API.
- Discord status sends the song info to your local Discord app.

## Repository layout

```
docs/        Feature notes
CHANGELOG.md Version history
(Lyra.exe itself is published on the Releases page)
LICENSE      MIT
```

## License

[MIT](LICENSE)
