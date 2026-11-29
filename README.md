# e11 Remote Play

*Made by e11hours AI Studio, vibe-coded by Claude.*

Play your PS5 or PS4 on your Mac, at home or away, with a controller or mouse and keyboard.

**[www.e11hours.com/remote-play](https://www.e11hours.com/remote-play)** · Get it on the Mac App Store · [Privacy policy](PRIVACY.md)

![Your PS5, now on your Mac](screenshots/01-Main.jpg)

## Features

- **1440p with Apple MetalFX:** the PS5 sends 1080p, your Mac's GPU upscales every frame
- **HDR and a steady 60 fps**
- **Zero-lag controller:** DualSense with haptics and adaptive triggers, Xbox and other pads, or mouse and keyboard with mouse aim
- **Sound your way:** play on several speakers at once, each with its own volume
- **Play from anywhere:** home Wi-Fi, or over the internet through PlayStation Network
- Screenshots in one click, picture looks, and simple console linking

You need a PS5 or PS4, your own games, and a good network connection.

## Screenshots

| | |
|---|---|
| ![1440p with MetalFX](screenshots/02-MetalFX.jpg) | ![HDR and smooth 60 fps](screenshots/03-HDR.jpg) |
| ![Zero-lag controller](screenshots/04-Controller.jpg) | ![Open worlds, sharper on your Mac](screenshots/05-Leonida.jpg) |
| ![Match night](screenshots/06-MatchNight.jpg) | ![Race the city](screenshots/07-Race.jpg) |
| ![Every shot lands](screenshots/08-Shooter.jpg) | ![Any controller](screenshots/09-AnyController.jpg) |
| ![Play from anywhere](screenshots/10-Anywhere.jpg) | |

More at **[www.e11hours.com/remote-play](https://www.e11hours.com/remote-play)**. This repository is the source code.

## Building

CMake + Ninja, Qt 6, FFmpeg, OpenSSL 3, SDL and libplacebo.

Mac App Store build:

```
TEAM_ID=ABCDE12345 PROFILE=path/to/profile.provisionprofile BUILD_NUMBER=1 \
  scripts/macos/build-appstore.sh
```

## License and credits

GNU Affero General Public License v3 with the OpenSSL exception; see [COPYING](COPYING) and
[LICENSES/](LICENSES). Includes code from Chiaki and chiaki-ng (see [README-chiaki-ng.md](README-chiaki-ng.md)).

Not endorsed or certified by Sony Interactive Entertainment, Rockstar Games or Take-Two Interactive.
PlayStation, PS4, PS5 and DualSense are trademarks of Sony Interactive Entertainment Inc.
Grand Theft Auto and GTA are trademarks of Take-Two Interactive Software, Inc.
e11: Remote Play does not include any games.
