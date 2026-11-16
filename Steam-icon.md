## Why start Plex from Steam

- Started from Steam, Plex runs on the performance profile the Frame reserves
  for games.
- 3D films only play with depth when Plex was started from Steam.

## From inside Plex

The **Steam** section of **Plex Media Player settings** appears when Steam is
installed.

- **Add Steam icon** writes a Plex entry into your Steam library, with library
  artwork. When the entry is already there, the row reads **Rewrite Steam icon**
  and writes that entry again, keeping its name.
- Artwork you set for the entry yourself is left as it is. Artwork written by
  an earlier version of the app is replaced.
- Restart Steam, or the headset, to see the entry in your library. Until then,
  the section says Steam has not loaded the new icon yet, and **Restart through
  Steam** is not offered.
- **Restart through Steam** closes Plex and asks Steam to start it again. It
  appears in Game Mode when the entry exists but this session was not started
  from Steam.

In Game Mode, when Steam has no entry for Plex, Plex offers to add one a few
seconds after you sign in:

- **Add icon** writes the entry and its artwork.
- **Not now** asks again next time Plex starts.
- **Never ask** stops the offer. **Add Steam icon** stays in the menu.

## With the script

`packaging/steam/plex-steam-shortcut.py` adds, lists and removes the entry, and
adds library artwork. It is in this repository, not in the installed app. It
needs only python3.

```
python3 packaging/steam/plex-steam-shortcut.py
```

With no arguments it shows a menu:

1. Add Plex to Steam, with its artwork.
2. Remove Plex from Steam, and its artwork.
3. Add artwork only, to the entry that is already there.
4. Show what is in Steam's shortcut file.

Each has a flag instead:

```
python3 packaging/steam/plex-steam-shortcut.py --add
python3 packaging/steam/plex-steam-shortcut.py --remove
python3 packaging/steam/plex-steam-shortcut.py --artwork
python3 packaging/steam/plex-steam-shortcut.py --list
```

- When Plex is already in Steam, `--add` leaves it alone. `-f` replaces it.
- `-n` shows what would change and writes nothing.
- `--help` lists the other options, including one image file per kind of
  artwork from anywhere.
- Restart Steam afterwards to see the change.

## Artwork

The artwork the app writes is next to the script, in `packaging/steam/`. The
script uses it unless the folder you run it from has its own. Name your own
images for where they go, as `.png` or `.jpg`:

| File name | Where Steam shows it |
| --- | --- |
| `portrait` | the tall tile in the library |
| `capsule` | the wide tile in rows and lists |
| `hero` | the banner across the top of Plex's page |
| `logo` | the name drawn over that banner, on a transparent background |
| `icon` | the small icon next to the name |

- The script replaces artwork that is already there. The app replaces only
  artwork written by an earlier version of the app.
- Any image you leave out is not changed. Without an `icon` image, the app's own
  icon is used.

## Steam's shortcut file

- Steam keeps non-Steam games in `shortcuts.vdf`. The app and the script both
  rewrite the whole file, and other games in it are written back unchanged.
- Before each write, the app copies the file to
  `~/.var/app/io.github.syberphunk.PlexMediaPlayer/data/plexmediaplayer/`, with
  the date and time in its name.
- Before its first write, the script copies the file to `shortcuts.vdf.bak`.
