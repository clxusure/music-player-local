# Changelog

## 1.14.0
- New: *Añadir foto…* in a song's options, to choose your own picture as its cover. It is kept inside Lyra, so the music file is not changed, and it is included in `.lyra` files.
- New: *Borrar también el archivo…*, below *Quitar de Canciones*, takes songs out of Lyra and deletes their files too. They go to the Recycle Bin on Windows and to the system trash on Android 11 or newer; on USB drives, network folders and older Android versions they are deleted for good.

## 1.13.0
- New on Windows: *Iniciar Lyra al encender la PC*, in *Ajustes*. Lyra waits silently next to the clock, without opening its window. It is off until you turn it on.
- Changed on Windows: Lyra opens faster (about 1.2 seconds instead of 1.5 on the PC used for testing).

## 1.12.2
- Fixed on Windows: with some MP3 files, skipping to another part of the song or resuming it halfway left the lyrics and the time bar behind the sound, by up to 10 seconds. Now they match wherever you skip.
- Fixed on Windows: in other MP3 files with a variable bitrate, the same jump could be about half a second off.

## 1.12.1
- Fixed on Android: opening *Biblioteca y ajustes* before Lyra had finished loading showed "Tienes la undefined" and every setting as turned off. Now it opens as soon as Lyra is ready.

## 1.12.0
- New on Windows: look for updates whenever you want, with the *Actualizar* button next to *Ajustes* or *Buscar actualización* in the tray icon's menu. Lyra says whether you already have the latest version, or downloads the new one and offers to restart.
- New on Android: *Buscar actualización* in *Biblioteca y ajustes*, below *Widgets*.
- Changed on Windows: the window can no longer be made narrower than 1200 pixels (before, 1080), to make room for the new button.

## 1.11.0
- New on Windows: select several songs by dragging a box from an empty spot, as in File Explorer. Hold Ctrl or Shift to add to the selection; the list scrolls when you drag past its edge.
- New on Android: hold a song to select it and keep dragging to select more. The buttons at the top add the selection to the queue or to a playlist.
- Changed on Android: holding a song selects it instead of opening its options, which are still in its three-dot button.

## 1.10.1
- Fixed on Windows: copying the invitation of a room showed an error when another program was watching the clipboard (for example, RustDesk).
- Fixed on Windows: closing Lyra during a room now deletes the borrowed songs right away, not the next time Lyra opens.

## 1.10.0
- New: listen together (*Escuchar juntos*). Open a room on a PC and friends join from Windows or Android with an invitation, on the same Wi-Fi or over the internet.
- The host accepts each person and chooses who only listens and who can also control the music.
- Rooms are encrypted, and guests do not need to have the songs.
- New: Lyra updates itself. On Windows the new version is used the next time Lyra opens; on Android Lyra tells you and you confirm. It can be turned off in settings.
- `Lyra.exe` now includes Cloudflare's free tunnel program, so the file is bigger (about 18 MB).

## 1.9.0
- New: Lyra for Android 8 or newer (`Lyra.apk`), for phones and tablets, with a lock screen player, three home screen widgets and a floating edge arrow.
- `.lyra` files move your music, lyrics, favorites, playlists and settings between PC and phone.
- Discord no longer asks for an application ID on Windows, and works on Android through the Discord app on the phone.

## 1.8.0
- Better song name cleanup: strips more download-site tags, such as "SpotiDownloader.com - Title - Artist".

## 1.7.0
- New global keyboard shortcut for the edge arrow, configurable in settings and active even when Lyra is in the background.
- Library check: songs deleted from the disk are removed from the library.
- Song file names can be cleaned up (removes "SpotDown" site tags and extra spaces in brackets); renames are logged.
- `Lyra.exe` is now distributed through GitHub Releases instead of a folder in the repository.

## 1.6.0
- First version published in this repository.
