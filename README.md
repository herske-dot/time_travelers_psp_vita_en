# Time Travelers (PSP) · English Translation Patch

English fan translation patch for **Time Travelers** (タイムトラベラーズ, PSP, `NPJH50597`).

> **This is not my translation.** The English script and the English graphics are the work of the [Time Travelers Translation](https://github.com/Time-Travelers-Translation) team, made for their fan translation of the Nintendo 3DS version. All credit for the translation goes to them. They allowed their text to be used here on the condition that it is not changed in substance. This project only ports their work to the PSP version: it fits the text to the PSP screen and engine, and reinserts it into the game.
> **No game data is included.** You need your own Japanese PSP image. The release is distributed only as an xdelta patch.

## Status

Work in progress. No patch has been released yet.

## Applying the patch (when released)

1. Dump your own copy of the Japanese PSP game to an ISO. The patch only accepts this image:

   | | |
   | --- | --- |
   | Disc ID | `NPJH50597` |
   | Size | 1,176,698,880 bytes |
   | SHA-256 | `b4ef3e3b2f19dcb2c7ace166666c22c6ead4db07cbb209494377ff3c2312ce48` |

2. Apply the patch with [xdelta3](https://github.com/jmacd/xdelta-gpl) or a GUI front end such as Delta Patcher:

   ```powershell
   WIP
   ```

3. Play the result on a PSP with custom firmware or in [PPSSPP](https://www.ppsspp.org/).

## How it works

- **Text.** The source is the Time Travelers Translation team's English script, mapped to the PSP game's IDs. Their wording is kept as written. Only line breaks, page splits and engine control codes are adapted to the PSP screen (480 × 272).
- **Graphics.** Where the team's 3DS English edition has a translated image, that image is ported to the PSP texture. Any other image is relettered to match the original's lettering style, based on pixel measurements. An image that fails the mechanical checks stays in Japanese.
- **Movies.** Japanese captions are removed and English is drawn in. The PMF files are re-encoded to the original disc syntax and size.

## Credits

**Translation: [Time Travelers Translation](https://github.com/Time-Travelers-Translation).** The English script, the translated graphics and the movie captions come from their fan translation of the 3DS version. If you enjoy this patch, the thanks belong to them.

**Movies.** The English movies are built on the team's Adobe After Effects project files, which they published with their [documentation](https://github.com/Time-Travelers-Translation/Documentation#movie-editing). Their templates gave the exact titles, fonts, layout and animation timing of every translated movie. The English captions in the trailers, the TIP videos and the opening title cards were rendered from those projects and placed over the PSP footage. Without their work files, the movies could not look like this.

A few strings exist only on the PSP and have no English in the 3DS script. The most notable are nine subtitles in the opening movie. Their English was written for this port.

## Special thanks

A huge thank you to the Time Travelers Translation team, not only for the translation itself, but also for their invaluable help on Discord. Onepiecefreak answered questions, explained how the game and their tools work, and gave great tips and pointers. This port would not exist without them and their work. Go check their site and support them at [Fan Translators International - Time Travelers Project Page](https://fantranslators.info/projects/time-travelers)

Also used:
- [Korean Time Travelers patch](https://github.com/snake7594/time-travelers-korean-patch) by snake7594, as the reference for the PSP formats and movie muxing
- LibKirk from [PPSSPP](https://github.com/hrydgard/ppsspp)
- [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed) by Christian Robertson (Apache License 2.0), the same font the 3DS translation uses

## AI tooling and assistance

This PSP port was made with use of AI tools.

**The translation itself is not AI-made**. It is the Time Travelers Translation team's human translation, used as written. Every translated graphic and movie was reviewed and approved by a human before it went into the patch.

Time Travelers is © Level-5. This is an unofficial fan project and is not affiliated with Level-5.
