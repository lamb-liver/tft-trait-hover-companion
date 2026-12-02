# TFT Trait Hover (TFT羈絆提示)

[繁體中文](README.md) · [Install guide](docs/install.md) · [Privacy Policy](docs/privacy.md) · [Changelog](CHANGELOG.md)

Forget what a trait or augment does while watching Teamfight Tactics? On Twitch or YouTube, hover a trait or augment icon in the player to see its Traditional Chinese name and in-game effect.

Author: 羊肝 (lamb liver), [lambliver.dev](https://lambliver.dev)

- Since 0.4.0 it is a pure Chrome extension: **no Python or other program to install**.
- Recognition runs in your browser and frames stay on your device. Version 0.4.9 and later download Set 19 tooltip text. See the privacy policy above for details.
- Shows only in-game names and descriptions. No recommendations, no opponent tracking.

## Install

**Chrome Web Store**: [TFT羈絆提示](https://chromewebstore.google.com/detail/dbecljlecmdjkahidjjgidepdjkifeoj). It installs in one click and updates automatically. See [release channels](docs/release-channels.md) for the version and set available on each channel.

**Archived build (load unpacked, desktop Chrome on Mac/Windows)**

1. Download the GitHub archive from [release channels](docs/release-channels.md).
2. Unzip it into a permanent folder (don't delete or move it later).
3. Open `chrome://extensions`.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and select the folder that contains `manifest.json`.

See [docs/install.md](docs/install.md) for details and troubleshooting.

## Use

1. Open a Twitch stream or YouTube video of TFT.
2. Click the toolbar icon or press Alt+Shift+Y (Mac: Option+Shift+Y). The badge shows 「讀」 while reading.
3. Hover over traits on the left, augment choice cards, or picked augments at the top left. Click again to stop.

## Extras

- **Power-saving mode** (extension settings): at least 3 s between scans, pauses 20 s after the pointer leaves the player. Even without it, scanning pauses when the tab is hidden, the video is paused or the pointer has been away for a minute.
- **Report wrong result** (button at the top right of the player while reading): saves the frame and results as a file in your Downloads folder; nothing is uploaded. Attach it to an [issue](https://github.com/lamb-liver/tft-trait-hover-companion/issues) if you want to report it.
- **Tier unknown**: augment +/++ tiers share an icon; when the tier can't be determined the tooltip says so and lists every tier.

Use the [recognition issue template](.github/ISSUE_TEMPLATE/recognition.md) to include the extension version, TFT set and patch, player, and context. A screenshot attachment is optional.

## Known limitations

- Mobile TFT layouts are not supported; mobile browsers cannot install extensions.
- Korean/Japanese stream overlays may hide some traits; the extension prefers showing nothing over guessing.
- Set 19 augments with shared icons display the effects for each tier.

## Local program (optional, legacy)

The Python programs (`ebs.py`, `companion.py`) were the matcher before 0.4.0 and are no longer needed. See [docs/install.md](docs/install.md#optional-local-program).

## License

Code is released under the [MIT License](LICENSE). Riot Games data, text and icons are not covered. OpenCV (Apache-2.0) and Emscripten licenses bundled in the zip are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Legal

TFT Trait Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
