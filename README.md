# LPlayer

A fast viewer for VFX and animation work: image sequences, video, audio and 3D scenes,
side by side in one timeline.

## Download

| | |
|---|---|
| **Windows** (64-bit Windows 10 or 11) | **[LPlayer-windows-x64.zip](https://github.com/All-Angles/lplayer/releases/latest/download/LPlayer-windows-x64.zip)** |
| **Mac with Apple silicon** (M1 or later) | **[LPlayer-mac-arm64.dmg](https://github.com/All-Angles/lplayer/releases/latest/download/LPlayer-mac-arm64.dmg)** |
| **Mac with Intel** | **[LPlayer-mac-x64.dmg](https://github.com/All-Angles/lplayer/releases/latest/download/LPlayer-mac-x64.dmg)** |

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

## What you can do

- Stack layers, scrub, loop, set in and out points, change speed
- Compare two versions: wipe, side by side, or difference
- Grade, apply .cube LUTs, and view in sRGB, Rec.709 or ACES
- Draw notes on frames
- Browse a USD file's objects, hide or solo them, and light models with HDRIs
- Render out to MP4, ProRes or PNG sequences
- Save everything as a project

## Licences

LPlayer is made by All Angles. It uses FFmpeg under the LGPL; the licence and the other
third-party notices are in the download (`FFmpeg-LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`).
