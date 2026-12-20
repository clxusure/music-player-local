# Lyra feature notes (v1.6.0)

Compiled from analyzing the 1.6.0 executable. Names in *italics* are the Spanish labels shown in the app.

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
Rich Presence over the local Discord IPC pipe, with optional cover art. Needs your own Discord application ID.
