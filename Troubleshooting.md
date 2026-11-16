## Update now fails in Game Mode

Plex installs its updates through Flatpak's portal, which asks for permission
first. Game Mode cannot show that question, so the permission has to be stored
once from a terminal in Desktop Mode:

```
flatpak permission-set flatpak updates io.github.syberphunk.PlexMediaPlayer yes
```

`flatpak permission-show io.github.syberphunk.PlexMediaPlayer` shows whether it
is stored. A terminal update never needs it:

```
flatpak update --user io.github.syberphunk.PlexMediaPlayer
```

## Plex is not in the Steam library after adding the icon

Steam reads its list of shortcuts only when it starts. Restart Steam, or the
headset.

## A 3D film plays flat, as two pictures next to each other

- Turn on **Play 3D files through the headset** in the **Stereoscopic 3D**
  section of **Plex Media Player settings**, the menu behind the cog in the
  bottom-left corner of the Plex window. It is not in Plex's own settings.
- Start Plex from your Steam library. The headset does not accept a picture
  from a program Steam did not start.
- If the file is detected the wrong way round, set **How 3D files are packed**
  by hand, or use **Swap left and right eye**.

## An HDR or Dolby Vision film looks flat, or works the processor hard

HDR and Dolby Vision files play in SDR. They are 10-bit video, and the Frame's
hardware decoder cannot output 10-bit video, so the processor decodes them
instead. See [Hardware decoding](Hardware-decoding).

## Installing again fails with `branch master already installed`

Remove the app and its remote first, then install again. See
[Reinstalling](Reinstalling-and-other-ways-to-install#reinstalling).

## Reporting a problem

1. In **Plex Media Player settings**, turn on **Keep extra logs and pictures**
   in the **Diagnostics** section.
2. Close Plex, start it again from Steam and make the problem happen.
3. In **Diagnostics**, choose **Save a problem report**. The report is saved to
   your Downloads folder. Tick **Include pictures in the report** only if the
   problem is with how the picture looks; the pictures show what was playing.
4. Open the report and check it before you share it. Server names, addresses,
   titles and account details are replaced, but Plex logs some free text the
   report cannot recognise.
5. [Open an issue](https://github.com/syberphunk/plex-media-player-aarch64/issues/new),
   say what you did and what happened, and attach the report and any
   screenshots.
6. Turn **Keep extra logs and pictures** off again.

## Finding the logs

1. In **Plex Media Player settings**, turn on **Keep extra logs and pictures**
   in the **Diagnostics** section. The more detailed log starts with the next
   launch.
2. Close Plex, start it again and make the problem happen.
3. The logs are in
   `~/.var/app/io.github.syberphunk.PlexMediaPlayer/data/plexmediaplayer/logs/`.
4. Turn **Keep extra logs and pictures** off again afterwards.

The version you are running is under **Updates** in **Plex Media Player
settings**.
