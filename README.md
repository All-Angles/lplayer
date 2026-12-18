# LPlayer

A fast viewer for VFX and animation work: image sequences, video, audio and 3D scenes,
side by side in one timeline.

**Free, with All Angles adverts.**

## Download

| | |
|---|---|
| **Windows** (64-bit Windows 10 or 11) | **[LPlayer-windows-x64.zip](https://github.com/All-Angles/lplayer/releases/latest/download/LPlayer-windows-x64.zip)** |
| **Mac with Apple silicon** (M1 or later) | **[LPlayer-mac-arm64.dmg](https://github.com/All-Angles/lplayer/releases/download/v0.17.0/LPlayer-mac-arm64.dmg)** (0.17.0) |
| **Mac with Intel** | **[LPlayer-mac-x64.dmg](https://github.com/All-Angles/lplayer/releases/download/v0.17.0/LPlayer-mac-x64.dmg)** (0.17.0) |

The Mac version of 0.18 is coming soon; until then the Mac links give 0.17.0.

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple
silicon, "Processor: … Intel" means Intel.

### Windows

Unzip it anywhere and run `LPlayer.exe`. Nothing to install.

Windows may show "Windows protected your PC" the first time, because LPlayer isn't code-signed
yet. Click **More info**, then **Run anyway**.

### Mac

Open the `.dmg` and drag **LPlayer** into **Applications**.

LPlayer isn't notarised by Apple yet, so the first time you open it macOS says it can't check
the app. Close that message, then open **System Settings → Privacy & Security**, scroll down
and click **Open Anyway** next to LPlayer. On older macOS versions you can instead Control-click
LPlayer in Applications and choose **Open**. You only need to do this once.

All versions and their notes are on the [Releases page](https://github.com/All-Angles/lplayer/releases).

## What it plays

- **Images:** OpenEXR (every layer and AOV), DPX, TIFF, PNG, JPEG, TGA, HDR and more, as numbered sequences
- **Video:** MOV, MP4, MXF, MKV, AVI and more (ProRes, DNxHD, H.264, H.265, AV1…), with sound
- **Audio:** WAV, MP3, FLAC, AAC and more, alone or under pictures
- **3D:** USD, FBX, glTF, Alembic, OBJ, STL, with animation, skinning and textures; OpenVDB smoke and fire
- **Particles:** Houdini `.bgeo` / `.bgeo.sc` and Krakatoa PRT caches, with their colour and size

## What you can do

- Stack layers, scrub, loop, set in and out points, change speed
- Compare two versions: wipe, side by side, or difference
- Grade, apply .cube LUTs, and view in sRGB, Rec.709 or ACES
- OpenColorIO colour management: the built-in ACES configs or your studio's own `config.ocio`
- Draw notes on frames
- Browse a USD file's objects, hide or solo them, and light models with HDRIs
- Render out to MP4, ProRes or PNG sequences, or just the sound as WAV or MP3
- Save everything as a project

## Licence

LPlayer is made by All Angles Limited and is **free for personal and commercial use**, by
individuals and organisations, worldwide, under the [LPlayer Licence](LICENSE.txt). There's no
account and nothing to pay. LPlayer itself is closed source; please link people to this page
rather than sharing copies.

LPlayer works offline and has no telemetry. It only goes online to fetch its news cards about
other All Angles products and to check for updates (once a day, which you can turn off in
Preferences); see section 7 of the licence.

LPlayer uses FFmpeg under the LGPL and other open-source components under their own licences;
these are in the download (`FFmpeg-LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`). The FFmpeg source
code for each version (and the LAME source, used for MP3 on Mac) is attached to that version's release.

Questions about the licence: info@allangleslimited.com
