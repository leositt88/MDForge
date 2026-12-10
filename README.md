# MDForge

**NetMD & Hi-MD MiniDisc recorder for macOS** — a native SwiftUI app for the Sony MZ-RH1
and other NetMD / Hi-MD USB recorders. Drag FLAC/MP3/M4A/ALAC/WAV in, record to MiniDisc
over USB, sign the disc with the deck's own secure-session command, and play it back.

> Not affiliated with Sony Corporation. MiniDisc and NetMD are trademarks of Sony Corporation.

## What it does

| Mode | Disc | Codec | Notes |
|---|---|---|---|
| SP | Normal MD (NetMD) | ATRAC1 | deck-encoded, 1× real time |
| LP2 | Normal MD (NetMD) | ATRAC3 132 kbps | 2× capacity |
| LP4 | Normal MD (NetMD) | ATRAC3 66 kbps | 4× capacity |
| MP3 | Hi-MD | MP3 256 kbps | fast file write, 10–70× |
| Hi-MD SP | Hi-MD | ATRAC3+ 256 kbps | the deck's Hi-SP mode |
| Hi-LP | Hi-MD | ATRAC3+ 64 kbps | ~4× Hi-MD SP capacity |

- Queue with live counters (tracks left, total runtime, disc free after queue),
  shift/cmd range selection, Select All / Clear.
- Hi-MD space guard: stops before a track that cannot fit, signs what was recorded.
- **Auto-sign after recording** (on by default): the deck's ICV secure-session
  signature is written with the same vendor command Sony's software uses, so
  ATRAC tracks play on the deck. Order that matters: record all tracks → sign once.
- Disc tools: erase / format (Normal MD over NetMD, Hi-MD vendor reformat),
  disc name (volume label), per-track playback on the Mac.
- Diagnostics built in: `verifymacs`, `readicv`, `icvcalc`, `probeblk`, `patchcodec`.

## Installing

**Requirements:** universal binary (Apple Silicon + Intel), macOS 13.0 (Monterey)
or newer, Sony NetMD/Hi-MD USB deck. NetMD LP2/LP4 modes need Apple Silicon
(their ATRAC3 encoder has no Intel slice yet); every other mode is universal.

1. Download the zip from **Releases** (app + signing helper + how-to).
2. Drag `MDForge.app` into *Applications* (delete older copies first).
3. If macOS blocks it: right-click → Open, or System Settings → Privacy & Security.
4. First disc insert: allow access to the removable volume when macOS asks.

The full colour setup & instruction manual ships in the release assets
(`MDForge-Setup-and-Instructions.pdf`) and in this repo.

## Signing on Macs with strict privacy

The in-app signing helper can be blocked by macOS' removable-volume privacy gate.
The app then offers **Sign via Terminal…**, which opens the identical signed
command in Terminal (the one context macOS already trusts for the disc):

```
sudo sh "/Applications/MDForge.app/Contents/Resources/mdforge-sign-disc.sh" "/Volumes/NO NAME"
```

## Third-party components

- **libhimd / linux-minidisc** — GPL-2.0
- **atracdenc** (ATRAC1/3/3+ encoder) — LGPL-2.1, © Daniil Cherednik and contributors
- **atrac-cleanroom / atrac-encoder** (ATRAC3 LP2/LP4) — MIT
- **LAME** (MP3) — GPL-2.0
- **FFmpeg** subset (decode/resample) — LGPL

License texts ship inside the app bundle (`Contents/Resources/Licenses`).

## Source availability

The application **source is not published**: the tree contains Sony EKB key
material used by the secure-session implementation. Binary releases and the
manual are distributed here; the third-party components above are named with
their licenses so their sources remain obtainable from their own projects.

## Version

Current release: **1.8.36 (build 122)** — universal (Intel + Apple Silicon); see Releases for the pack and manual.
See [CHANGELOG.md](CHANGELOG.md) for the full version history.

## Requesting UI changes (how to get exactly your design)

**Reference format:** send a **PNG cropped to the component**, at the app's
normal window zoom (2× Retina is fine). A PNG screenshot is ground truth —
fonts, colours and spacing as you see them. Use **SVG only for embeddable
vector chrome** (panel artwork, icons): its text/digits are outlines with
placeholder values, so geometry still comes from the PNG. Avoid full-desktop
screenshots and heavily annotated images.

**Prompt that works (copy-paste):**

```
Match this reference pixel-for-pixel for the MDForge [component]:
- Attached: PNG cropped to the component, app at normal zoom.
- Keep ALL existing behaviour/controls; change only layout, spacing,
  typography and colours.
- Method: measure the PNG (pixel clusters), rebuild the component as an
  absolute-coordinate layout in a locked-size panel, then re-capture my
  build and diff the measured gaps against the reference; iterate until
  every gap is within ±2 px. Report the measured numbers in your reply.
- Don't touch other parts of the app. Bump version, pack, release as usual.
```

**Iteration loop:** send the cropped PNG → the change is measured, built and
self-verified against your reference (gap numbers reported back) → if one
element still differs, one line is enough: *"FRAMES label 2px left"*. The
player panel is an absolute-coordinate layout, so single elements can be
nudged by exact pixel values without a new image.
