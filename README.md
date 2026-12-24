# Raven PIP (`raven_pip`)

A [tinkerglass](https://github.com/tinkerglass-org/tinkerglass) mod for DJI Goggles 3
(firmware 01.00.1600).

| Double tap | Full screen | Small |
|---|---|---|
| Stock | the goggles' cameras | the drone's video |
| With this mod | the drone's video | the goggles' camera, top left |

A second double tap goes back to the normal view. The mod has one setting, **Drone full screen,
camera small**: off gives DJI's view at the next double tap.

## Status: alpha

Tested on one pair of goggles, as a temporary (RAM) install of the version this repository was
made from, with a drone connected: the swap, the swap back and the setting all work.

Not tested yet:

- the package from this repository (new mod ID, settings path handed over differently);
- a permanent install, and starting with the goggles;
- together with other mods.

Without a drone connected the view is not useful: the camera ends up behind DJI's own screen.

The mod does not run next to [Real View Wide](https://github.com/tinkerglass-org/tinkerglass-mod-realview-wide):
both change the same view inside the same DJI process, so the installer refuses the pair. Real
View Wide 0.7.0 and later has a similar swap of its own (*Full view if DJI's PiP is on: drone*).

## How it works

DJI's media server (`dji_media_server`) builds the double-tap view, not the goggles' menu
(`dji_glasses`), where tinkerglass loads mods. `raven_pip.c` therefore runs in both:

- **In `dji_glasses`**, before the menu starts: it restarts the media server with this library
  preloaded. `dji_media_player` is restarted too; otherwise it stops answering the new server
  and the screen stays black. If the new server does not come up, the stock one is started again.
- **In `dji_media_server`**, at a double tap: the camera is scaled to 640 x 360 (its display plane
  cannot scale by itself) and placed at 64,48 above the drone's picture. The virtual screen
  with the drone's video is enlarged to fill the display, half a second after the view
  opens: earlier than that, the video stayed black.

The size and place of the virtual screen were measured on the goggles. The mod checks that the
projector holds DJI's stock values before it changes them.

Nothing is written to a partition. The media server keeps the mod's code until it is restarted:
after removing the mod, power cycle the goggles.

## Build

Needs Node 24, pnpm and the Android NDK (`ANDROID_NDK_HOME`):

```sh
git clone https://github.com/tinkerglass-org/tinkerglass
git clone https://github.com/raven-analog/pip-raven tinkerglass/mods-external/raven_pip
cd tinkerglass && pnpm install
pnpm tg dev pack --dir=mods-external/raven_pip   # out/tinkerglass-mod.zip
pnpm tg dev push raven_pip                       # try it on the goggles until the next restart
```

CI builds the package on `main` and on pull requests. A `v<version>` tag that matches `mod.json`
publishes a release. The marketplace also needs the topic `tinkerglass-mod` on this repository.

## Licence

[AGPL-3.0-or-later](LICENSE); credits in [NOTICE](NOTICE). Not affiliated with or endorsed by DJI.
