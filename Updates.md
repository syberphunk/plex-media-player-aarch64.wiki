## How Plex finds an update

- Plex compares the build it is running with the build the published
  repository offers. A release that keeps its version number but has new
  contents is still found.
- The release notes come from the GitHub release.
- By default Plex checks every time it starts.

## The Update available screen

It shows the new version and its release notes, with these choices:

- **Update now** downloads and installs the update, then offers **Restart app
  now** or **On next launch**.
- **Close** leaves the update for now. It is offered again next time Plex starts.
- **Skip this version** stops this version being offered. A later version is
  still offered. **Stop skipping a version** in **Plex Media Player settings**
  undoes it.
- **Never** turns update checking off, after a confirmation.

## Settings

These are in the **Updates** section of **Plex Media Player settings**.

- **Installed** shows the version you are running.
- **Check for updates** checks now.
- **Install update** appears when an update is available.
- **Release notes** shows what changed in the latest release.
- **Check for updates automatically** turns the scheduled check on or off.
- **How often to check**: every time Plex starts (the default), once a day,
  once a week, or only when you ask.

## Updating in Game Mode

**Update now** needs a permission that Game Mode cannot ask you for. Grant it
once from a terminal in Desktop Mode:

```
flatpak permission-set flatpak updates io.github.syberphunk.PlexMediaPlayer yes
```

Without it, **Update now** fails in Game Mode.

## Updating from a terminal

```
flatpak update --user io.github.syberphunk.PlexMediaPlayer
```

This does not need the permission above.
