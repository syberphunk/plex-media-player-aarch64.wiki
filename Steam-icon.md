Start Plex from your Steam library rather than from the **+** menu or from
Desktop Mode. Started from Steam, Plex runs with the performance the Frame
gives games, and the headset only accepts a 3D picture from a program Steam
started.

## From inside Plex

Open **Plex Media Player settings** with the cog in the bottom-left corner of
the Plex window. Its **Steam** section has:

- **Add Steam icon** writes a Plex entry into your Steam library. Steam reads
  its shortcut list when it starts, so restart Steam and then open Plex from
  your library. When the entry is already there, the same row reads **Rewrite
  Steam icon**.
- **Restart through Steam** closes Plex and asks Steam to start it again. It
  appears when the icon exists but Steam did not start this session.

When Plex runs in Game Mode without an icon, it offers to add one after you
sign in, with **Add icon**, **Not now** and **Never ask**. *Never ask* stops the
offer; the rows in the menu stay.

The entry added this way uses the app's own icon and has no library artwork,
so its tiles in the Steam library are blank. The script below can add
artwork.

## With the script

`packaging/steam/plex-steam-shortcut.py` also sets artwork, lists and removes
the entry. It is in this repository, not in the installed app, and needs
python3 and nothing else.

Run it with no arguments and it asks what to do:

```
python3 packaging/steam/plex-steam-shortcut.py
```

Pick 1 to add Plex, then restart Steam and it is in your library. Steam only
reads its shortcut file when it starts, and overwrites it when it exits, so
changes appear after a restart. Close Steam first if you can; the script works
either way.

Steam has no artwork for a game it did not install, so the tiles stay blank
until you supply images. Put them in the same folder as the script, named for
where you want them to appear:

| File name | Where it appears |
| --- | --- |
| `portrait.png` | the tall tile in your library, 600x900 |
| `capsule.png` | the wide tile in rows and lists, 920x430 |
| `hero.png` | the banner across the top of the Plex page, 1920x620 |
| `logo.png` | the name drawn over that banner, transparent background |
| `icon.png` | the small icon next to the name in list view |

`.jpg` works as well as `.png`. Use whichever of the five you want and leave the
rest out, and the ones you leave out are not touched. Steam files artwork under
a number of its own that it gives the shortcut; the script reads that number out
of Steam's file, so there is nothing for you to look up. Without an `icon` image
the icon the Flatpak itself installs is used. No images are included in this
repository.

If Plex is already in your library, pick 3 and it puts the artwork on the
shortcut that is already there. Removing Plex with 2 deletes its artwork as
well.

Every menu option has a flag, if you would rather skip the menu:

```
python3 packaging/steam/plex-steam-shortcut.py --add
python3 packaging/steam/plex-steam-shortcut.py --artwork
python3 packaging/steam/plex-steam-shortcut.py --list
python3 packaging/steam/plex-steam-shortcut.py --remove
```

Add `-n` to any of them to be told what would happen without anything being
written. `--help` lists the rest, including how to point at one image file
somewhere else.

Steam keeps non-Steam games in `shortcuts.vdf`, a binary file, so the script
rewrites the whole thing. Other games in it come back out as they went in, tags
and play times included, and it copies the file to `shortcuts.vdf.bak` before
its first write.

