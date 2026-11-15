## Reinstalling

Running the install line again fails with `branch master already installed`.
Remove the app and the remote the install created, then run the install line
from the [README](https://github.com/syberphunk/plex-media-player-aarch64#install) again:

```
flatpak uninstall --user -y io.github.syberphunk.PlexMediaPlayer
flatpak remote-delete --user plex-media-player-aarch64
```

Your Plex settings and sign-in are kept. Use `--delete-data` on the first line
to remove them as well.

## Installing from the release tarball

Each [release](https://github.com/syberphunk/plex-media-player-aarch64/releases/latest)
carries the repository as `plex-media-player-aarch64-repo.tar.gz`. To install
from it without the published repository, download it, then in the same folder
run:

```
mkdir -p plex-media-player-aarch64-repo
tar -xzf plex-media-player-aarch64-repo.tar.gz -C plex-media-player-aarch64-repo
curl -fsSL https://raw.githubusercontent.com/syberphunk/plex-media-player-aarch64/master/packaging/flatpak/signing-key.asc | gpg --dearmor > signing-key.gpg
flatpak remote-add --user --gpg-import=signing-key.gpg plex-media-player-aarch64 \
    "file://$PWD/plex-media-player-aarch64-repo"
flatpak install --user plex-media-player-aarch64 io.github.syberphunk.PlexMediaPlayer
```

The key's fingerprint is `5B835A64 C562436E BF9BBDDB B9634B40 3133AD1F`.

This uses the same remote name as the published install, so remove that first,
as in [Reinstalling](#reinstalling). Updates then come from the folder, not
from the published repository.
