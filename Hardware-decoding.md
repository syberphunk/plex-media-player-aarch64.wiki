## What the Frame decodes in hardware

- H.264, HEVC and VP9, in 8-bit only.
- 10-bit video is decoded by the processor instead. The Frame's hardware decoder
  cannot output 10-bit video.
- HDR and Dolby Vision files are 10-bit, so the processor decodes them. They
  play in SDR.
- Every other codec is decoded by the processor.

On other devices, Plex uses a V4L2 or VA-API hardware decoder where there is
one.

## Checking that it is in use

The log is
`~/.var/app/io.github.syberphunk.PlexMediaPlayer/data/plexmediaplayer/logs/plexmediaplayer.log`.
A file playing on the hardware decoder logs a decoder whose name ends in
`_v4l2m2m`:

```
vd: Selected decoder: vp9_v4l2m2m - V4L2 mem2mem VP9 decoder wrapper
```

The next line, `vd: Using software decoding.`, is expected and does not mean
the processor is decoding. The decoder named on the line before is the one in
use.

A 10-bit file logs why it is not using the hardware decoder:

```
not using hevc_v4l2m2m for hevc profile main 10 - stream is 10 bit, decoder emits 8 bit - falling back to software
```

## Turning it off

- **Hardware decoding** in Plex's own video settings turns off all hardware
  decoding.
- To turn off only the Frame's hardware decoder, start Plex with:

  ```
  flatpak run --env=PMP_NO_V4L2_DECODE=1 io.github.syberphunk.PlexMediaPlayer
  ```

## Device access

Plex has access to all devices (`--device=all`), because Flatpak has no
narrower permission for video decoders.
