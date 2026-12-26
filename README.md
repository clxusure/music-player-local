# Lyra

A local music player for Windows and Android, made for me with Claude Code in my free time.
It plays the music already on your PC or phone, shows synced lyrics, and can tell Discord what you are listening to.

> The app interface is in **Spanish**. This README is in English.

**Current version:** 1.14.0 &nbsp;|&nbsp; **Platform:** Windows (WPF, .NET Framework 4.x) and Android 8+ &nbsp;|&nbsp; **License:** MIT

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
- **Select several songs**: on Windows, draw a box from an empty spot, as in File Explorer (Ctrl adds to the selection); on Android, hold a song and drag. Then queue them, add them to a playlist or export them together.
- **Playlists**: create, rename, delete, drag songs onto them, save the queue as a playlist.
- **Favorites** (heart button) and a **play queue** (play next, add to queue, clear, remove).
- **Shuffle** and **repeat** (off, this song, whole playlist).
- **Synced lyrics**: import `.lrc` or `.txt` files, add, change or remove a lyric per song, and follow the current line while the song plays. Lyrics can also be shown with the spinning disc view.
- **Cover art**: shows the cover inside each file, or a photo you choose for the song. For Discord, it can look up covers on iTunes.
- **Sleep timer**: pause after N minutes or when the current song ends.
- **Mini player** and an edge panel, plus a **tray icon**: Lyra keeps playing in the background when you close the window (use the tray icon to quit).
- **Start with Windows** (optional): turn on **Ajustes > Iniciar Lyra al encender la PC** and Lyra waits silently next to the clock.
- **Listen together**: open a room and friends hear the same song at the same second, at home or over the internet. See [below](#listen-together).
- **Automatic updates**: Lyra looks for new versions here and updates itself, and you can also check by hand. See [below](#updates).
- **Discord Rich Presence**: show the song, artist and cover in your Discord status.
- **Delete songs**: take them out of Lyra and keep the files, or delete the files too (Recycle Bin on Windows).
- **Library check**: songs deleted from the disk are removed from the library automatically.
- **Filename cleanup**: tidies song file names (for example, strips "SpotDown" site tags and stray spaces in brackets) and keeps a record of the renames.
- **Global shortcut** for the edge arrow: choose your own key combination (at least two of Ctrl, Alt, Shift or Win plus a key); it works even while Lyra is in the background.
- **Export / import** your whole collection as a `.lyra` file (music, lyrics, photos, playlists and settings) to move it to another PC, or between PC and phone.
- Follows the Windows **light / dark** theme and only allows one open copy.

### Only on Android

- **Lock screen player** with cover, lyrics and controls; swipe up to unlock.
- **Home screen widgets**: player bar, player with lyrics, and cover.
- **Floating edge arrow** that opens a small player over other apps, with a quick settings button.
- Layouts for **phone and tablet**.

Tray icon, taskbar buttons, the keyboard shortcut and opening a room are only on Windows. Phones and tablets can join rooms.

More detail in [`docs/FEATURES.md`](docs/FEATURES.md).

## Listen together

1. On a PC, choose **Escuchar juntos > Crear sala** and copy the invitation.
2. Send it to a friend. They paste it in **Escuchar juntos**, in Lyra for Windows or Android.
3. Accept them. You decide whether each person only listens or can also control the music.

- Your PC is the server: it sends the song that is playing, so guests do not need to have it. The room ends when you close Lyra.
- Guests only receive the current and the next song, in temporary files that Lyra deletes when they leave. People you let control the music can also see the titles in your library.
- Everything between the Lyras is encrypted with a key that only travels in the invitation, so share it privately.
- Friends outside your Wi-Fi connect through a free Cloudflare tunnel that is built into `Lyra.exe`: no account, no extra program and no router changes. Cloudflare gives no guarantee that this free service is always available, and at busy times it can take several minutes until people outside can join. Lyra tells you when the room is ready for them. You can turn it off before creating the room.
- The first time you open a room, Windows may ask whether to allow Lyra on your network. Allow it so that people on the same Wi-Fi can connect directly.
- Only share music you have the right to share.

## Updates

Since 1.10.0 Lyra looks for new versions on this Releases page. Older versions have to be updated by hand once.

- **Windows**: Lyra downloads the new version, checks its signature and uses it the next time it opens, so your music is not interrupted. To use it right away, right-click the tray icon and choose to restart.
- **Android**: Lyra tells you when there is a new version. Tap **Actualizar** and confirm in Android. Lyra closes when it is done, so open it again. The first time, Android asks you to allow Lyra to install apps.
- **Check by hand** (since 1.12.0): on Windows, press **Actualizar** next to **Ajustes**, or right-click the tray icon and choose **Buscar actualización**; on Android, open **Biblioteca y ajustes > Buscar actualización**. This also works with automatic updates turned off.
- To turn it off: **Ajustes > Actualizar Lyra automáticamente** on Windows, **Ajustes > Buscar versiones nuevas** on Android.

## Discord setup (optional)

Since 1.9.0 there is nothing to set up: no application ID is needed. Turn it on or off in **Ajustes > Mostrar en Discord lo que escucho**.

- **Windows**: the Discord desktop app must be open. If it is closed, Lyra keeps retrying.
- **Android**: the Discord app must be installed and signed in on the same phone.

## Requirements

- Android version: Android 8 or newer.
- Windows version: Windows 10 or 11 (icons use the *Segoe Fluent Icons* font, with *Segoe MDL2 Assets* as fallback).
- .NET Framework 4.x, already included in Windows 10/11.
- Internet is only used for iTunes cover lookups, Discord status, updates and rooms with people outside your Wi-Fi.

## Privacy

- Your library, playlists and settings stay on your device (on Windows, `biblioteca.json` and related files in your user profile).
- Cover lookup sends the song and artist name to the public iTunes Search API.
- Discord status sends the song info to the Discord app on the same device. The Android version does this with the Discord Social SDK.
- Looking for updates only downloads a small file from GitHub. Nothing about you or your music is sent.
- A room sends the current song, its lyrics and the names in the room to the people you accept. With the internet option on, that data passes encrypted through Cloudflare, under [Cloudflare's terms](https://www.cloudflare.com/website-terms/).
- Lyra is a personal project, not affiliated with Discord, Apple or Cloudflare.

## Repository layout

```
docs/        Feature notes
CHANGELOG.md Version history
(Lyra.exe and Lyra.apk are published on the Releases page)
LICENSE      MIT
```

## License

[MIT](LICENSE)

`Lyra.exe` includes [cloudflared](https://github.com/cloudflare/cloudflared) 2026.12.2 by Cloudflare, unmodified, under the [Apache License 2.0](https://github.com/cloudflare/cloudflared/blob/master/LICENSE).
