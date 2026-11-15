**Plex Media Player settings** is the menu this app draws over the Plex
client, for the settings Plex's own preferences cannot carry. It is separate
from Plex's own settings. Open it with:

- the cog, which appears when you move the pointer;
- the Menu or Start button on a controller (button 7);
- `F1` on a keyboard.

Where the cog is:

- When nothing is playing, it is in the bottom-left corner of the Plex window.
- While a 3D film is playing, it is in the middle of the right-hand edge.
- While a flat film is playing, it is hidden. Use the controller button or the
  key instead.

Up and down move between rows. Enter, Return or Space activates a row; left and
right change a drop-down without opening it. Escape or the controller's Back
button closes the menu, as does **Close**. Each section has its own defaults
button, and **Restore all defaults** resets every setting in the menu.

## Sections

- **Account** — sign in to Plex, and Online Media Sources.
- **Updates** — the installed version, *Check for updates*, *Release notes*,
  *Check for updates automatically*, *How often to check* (every time Plex
  starts, once a day, once a week, or only when you ask) and *Stop skipping a
  version*. See [Updates](Updates).
- **Downloads** — *Save downloads to* the Downloads folder, Plex's own data
  folder, or a folder you choose; *Ask before every download*.
- **Stereoscopic 3D** — see [3D video](3D-video).
- **Diagnostics** — *Keep extra logs and pictures*, for reporting a problem; see
  [Troubleshooting](Troubleshooting).
- **Keys and remotes** — *Key that opens this menu* (`F1`–`F4`, `F8` or `Menu`)
  and *Gamepad button that opens this menu* (buttons 2, 3, 6, 7, 8, 9, 10, or
  none), and the keys Plex already answers to.
- **Steam** — *Add Steam icon* and *Restart through Steam*. See
  [Steam icon](Steam-icon).
- **Display** — *Text size in this menu* (normal, large, larger) and *High
  contrast*. Both apply to the menu and the update messages, not to the Plex
  client itself.

Settings are stored in
`~/.var/app/io.github.syberphunk.PlexMediaPlayer/data/plexmediaplayer/plexmediaplayer.conf`.
