# LyricFlow

**Word-synced lyrics and animated artwork for MusicBee.** LyricFlow adds a dedicated, customizable lyrics view with artwork motion, beat response, and controls for finding cover art.

> **Current release: 4.3** · Windows 10 · MusicBee

## Preview

These SVG previews illustrate the LyricFlow layout and settings. Replace them with captures from your MusicBee setup if you want the repository page to show your exact theme and library.

![LyricFlow player preview](docs/screenshots/lyricflow-preview.svg)

![LyricFlow settings preview](docs/screenshots/settings-preview.svg)

## Features

- Word-synchronized lyrics with per-letter emphasis for sustained words.
- Animated gradient background and smooth artwork transitions.
- Artwork response to beats and changes in bass, treble, and loudness.
- Animated artwork lookup in the playing track’s album folder (`cover.mp4` and other supported video files, or GIF).
- **Locate animated cover…** to choose a video or GIF from the album folder.
- VLC playback fallback when Windows cannot decode an animated cover. VLC must be installed for this fallback.
- Artwork sizing that preserves portrait and non-square aspect ratios.
- Customizable lyric appearance, motion, colors, and sync settings.

## Install

1. Download [`LyricFlow-4.3.zip`](LyricFlow-4.3.zip) from this repository.
2. Extract the ZIP. It contains `mb_LyricFlow.dll` and `README.txt`.
3. In MusicBee, open **Edit → Preferences → Plugins → Add Plugin** and select the extracted `mb_LyricFlow.dll` (or copy it into MusicBee’s `Plugins` folder).
4. Restart MusicBee if it asks you to.
5. Open the **LyricFlow** tab. Use the artwork context menu to locate an animated cover or choose a still image.

## Animated cover files

LyricFlow checks the folder containing the playing audio file. Put the animated file in that album folder; `cover.mp4` is the preferred filename. The Windows media decoder is tried first, then VLC if installed. VLC support depends on VLC being present on the computer.

## Artist and album links

Artist and album links open a matching view in MusicBee’s Music tab. MusicBee’s plugin API does not expose direct selection of its native artist or album tile, so LyricFlow uses the available in-tab match function.

## Build contents

- [`LyricFlow-4.3/`](LyricFlow-4.3/) — release DLL and quick notes
- [`LyricFlow-4.3-source.zip`](LyricFlow-4.3-source.zip) — C# source package
- [`LyricFlow-4.3.zip`](LyricFlow-4.3.zip) — install package

## Troubleshooting

- **Animated cover is still:** make sure the file is in the album folder and that VLC is installed if Windows cannot decode it. Right-click the artwork and use **Locate animated cover…** to select it again.
- **Still artwork appears:** check the LyricFlow artwork menu and select **Use animated artwork**.
- **Artist or album link:** it should open MusicBee’s Music tab with a matching result. It does not select the native artist/album tile directly.

## License

Add the project’s license here before publishing the repository. Do not describe the project as open source until a license has been chosen and included.
