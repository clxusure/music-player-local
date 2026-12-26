# Lyra feature notes (v1.14.0)

Describes the Windows version, plus a section for Android. Names in *italics* are the Spanish labels shown in the app.

## Library
- Scan the whole PC (*Buscar en el PC*), pick one folder (*Elegir carpeta*), or import a `.lyra` file (*Importar*).
- The scan skips system and junk folders (Windows, Program Files, ProgramData, AppData, Recycle Bin, node_modules, OneDrive and similar) and reserved file names.
- Songs can be removed from the library (*Quitar de Canciones*) and shown in Explorer (*Mostrar en la carpeta*). Files are not deleted.
- **Deleting the file too** (*Borrar también el archivo…*, added in 1.14.0): asks first. On Windows the song and its `.lrc` go to the Recycle Bin, except on USB drives and network folders, where they are deleted for good. On Android 11 or newer the song goes to the system trash; on older versions it is deleted for good. If the song is playing, Lyra goes on with the next one.
- **Photos** (*Añadir foto…*, *Cambiar foto…*, *Quitar foto*, added in 1.14.0): any picture as the cover of a song. It is kept inside Lyra and the music file is not changed. Discord cannot show it.

## Navigation
Home (*Inicio*), Songs (*Canciones*), Artists (*Artistas*), Albums (*Álbumes*), Recent (*Recientes*), Favorites (*Favoritas*), playlists, search results.

## Playback
Play/pause, previous, next, seek, volume and mute, shuffle, repeat (off / one / all), queue, sleep timer, Windows taskbar integration (thumbnail buttons).

## Selecting several songs (added in 1.11.0)
- **Windows**: dragging from an empty spot (the blank part of a row, the space below the songs or the title area) draws a box that selects every song it touches. Ctrl or Shift adds to the selection, and Ctrl and a click adds or removes one song. Dragging a cover or a title still takes the song to a playlist.
- **Android**: holding a song selects it, and dragging selects more; a tap adds or removes one. The buttons at the top work on the whole selection.
- The queue works with one song at a time.

## Lyrics
- Files: `.lrc` and `.txt`; timestamps `[mm:ss.xx]`, enhanced word tags `<mm:ss.xx>`, and metadata tags (`ti`, `ar`, `al`, `offset`, ...).
- Lyrics are matched to songs by name when imported in bulk.
- Two views: lyrics (*Ver la letra*) and the disc (*Ver el disco*).

## Collections (`.lyra`)
A `.lyra` file bundles music, lyrics, photos, playlists and settings. It can export everything, one playlist, only favorites, or the current selection, and warns if it comes from a newer Lyra.

## Discord
Rich Presence over the local Discord IPC pipe, with optional cover art. Since 1.9.0 no application ID is needed. On Android it goes through the Discord Social SDK to the Discord app on the phone.

## Listen together (added in 1.10.0)
- **Open a room** (*Escuchar juntos > Crear sala*), only on Windows. Up to 10 people; each one has to be accepted.
- **Roles**: *Solo escucha* hears the music. *Puede controlar la música* can also play, pause, skip, seek and add songs from the host's library to the queue. The host's PC checks every request.
- **Sync**: guests follow the host's position and correct themselves. The next song is sent in advance.
- A listener's pause is only for them; when they press play they catch up with the room.
- If the connection drops, guests reconnect on their own without asking again.
- When a guest leaves, their own song and queue come back as they were.
- **Over the internet**: Lyra checks from outside that the room can be reached before saying so. Until then the invitation only works on the same Wi-Fi.
- **Security**: AES-256 with an HMAC-SHA256 signature on every packet, with new keys for each connection.
- Known limit: the format must be one the guest's device can play. Android cannot play `.wma`.

## Automatic updates (added in 1.10.0)
- Lyra looks for a new release shortly after opening and every 12 hours.
- **By hand** (added in 1.12.0): *Actualizar* next to *Ajustes* and *Buscar actualización* in the tray icon's menu on Windows; *Buscar actualización* in *Biblioteca y ajustes* on Android. Lyra answers that it is up to date, that it could not check, or that a new version is ready (Windows) or available (Android). On Windows it never restarts by itself.
- **Windows**: each release carries a file (`lyra-update.txt`) with the version and SHA-256 of `Lyra.exe`, signed with a private key. Lyra refuses anything that does not match. If the folder does not allow changes, Lyra says so and stays as it is.
- **Android**: the system only accepts an `.apk` signed with Lyra's own key, and always asks before installing.

## Android (added in 1.9.0)
- **Lock screen player** (*Reproductor en la pantalla de bloqueo*): off by default; needs the "display over other apps" permission. Swiping up unlocks the phone; the X closes it and the music keeps playing.
- **Widgets** (*Widgets*, in the options menu): player bar, player with lyrics, and cover.
- **Floating arrow** (*Flecha en el borde derecho*): opens a small player over other apps. It can also be toggled from Android's quick settings.
- **Background playback**, headphone buttons, sleep timer and `.lyra` import and export.

## Added in 1.7.0
- **Start with Windows** (*Iniciar Lyra al encender la PC*, added in 1.13.0, off at first): Lyra starts without a window and waits next to the clock. It can also be turned off in the Task Manager. If `Lyra.exe` is moved to another folder, turn it on again.
- **Edge arrow shortcut**: a global key combination (at least two of Ctrl, Alt, Shift, Win plus another key) that toggles the edge arrow, even when Lyra is running in the background. Lyra warns if another app already uses the combination; Esc cancels and Del removes the shortcut.
- **Library check**: songs that were deleted from the disk are dropped from the library.
- **Filename cleanup**: removes "SpotDown" site tags and stray spaces inside brackets from song names, and writes the renames to a `nombres.csv` log.
