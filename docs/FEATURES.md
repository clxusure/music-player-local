# Lyra feature notes (v1.9.0)

Describes the Windows version, plus a section for Android. Names in *italics* are the Spanish labels shown in the app.

## Library
- Scan the whole PC (*Buscar en el PC*), pick one folder (*Elegir carpeta*), or import a `.lyra` file (*Importar*).
- The scan skips system and junk folders (Windows, Program Files, ProgramData, AppData, Recycle Bin, node_modules, OneDrive and similar) and reserved file names.
- Songs can be removed from the library (*Quitar de Canciones*) and shown in Explorer (*Mostrar en la carpeta*). Files are not deleted.

## Navigation
Home (*Inicio*), Songs (*Canciones*), Artists (*Artistas*), Albums (*Álbumes*), Recent (*Recientes*), Favorites (*Favoritas*), playlists, search results.

## Playback
Play/pause, previous, next, seek, volume and mute, shuffle, repeat (off / one / all), queue, sleep timer, Windows taskbar integration (thumbnail buttons).

## Lyrics
- Files: `.lrc` and `.txt`; timestamps `[mm:ss.xx]`, enhanced word tags `<mm:ss.xx>`, and metadata tags (`ti`, `ar`, `al`, `offset`, ...).
- Lyrics are matched to songs by name when imported in bulk.
- Two views: lyrics (*Ver la letra*) and the disc (*Ver el disco*).

## Collections (`.lyra`)
A `.lyra` file bundles music, lyrics, playlists and settings. It can export everything, one playlist, only favorites, or the current selection, and warns if it comes from a newer Lyra.

## Discord
Rich Presence over the local Discord IPC pipe, with optional cover art. Since 1.9.0 no application ID is needed. On Android it goes through the Discord Social SDK to the Discord app on the phone.

## Android (added in 1.9.0)
- **Lock screen player** (*Reproductor en la pantalla de bloqueo*): off by default; needs the "display over other apps" permission. Swiping up unlocks the phone; the X closes it and the music keeps playing.
- **Widgets** (*Widgets*, in the options menu): player bar, player with lyrics, and cover.
- **Floating arrow** (*Flecha en el borde derecho*): opens a small player over other apps. It can also be toggled from Android's quick settings.
- **Background playback**, headphone buttons, sleep timer and `.lyra` import and export.

## Added in 1.7.0
- **Edge arrow shortcut**: a global key combination (at least two of Ctrl, Alt, Shift, Win plus another key) that toggles the edge arrow, even when Lyra is running in the background. Lyra warns if another app already uses the combination; Esc cancels and Del removes the shortcut.
- **Library check**: songs that were deleted from the disk are dropped from the library.
- **Filename cleanup**: removes "SpotDown" site tags and stray spaces inside brackets from song names, and writes the renames to a `nombres.csv` log.
