# MDForge changelog

## 1.8.52 (build 138) — By-folder library, album artwork & auto-play fixes
- Library "By folder" view: folder tiles fill the row; opening a folder shows only
  its albums with an "All albums" back chip; drop an image on a tile to replace the
  folder cover; Volume/Part/CD/Disc sub-folders merge into one album (plus a manual
  right-click merge for any layout).
- Whole-album artwork: "Apply to Album…" writes one image to every song of the album;
  the web-results dialog gains "Apply to Album", which web-fills same-album songs by
  title match only.
- Database-only cleanup: remove a song, an album card or a whole folder section from
  the library (confirm dialog; files on disk untouched).
- Auto-play-next restored and hardened: cross-album end-of-track chaining on an
  independent detector timer, with "EOF:" diagnostics in the Log panel.
- Grid stability: album order freezes while web lookups are in flight; deterministic
  tie-breaks in every sort mode.
- NAS tab removed from the main app — NAS streaming is the separate MDForge Stream
  web client / Android app.

## 1.8.36 (build 122) — Discogs web-info source
- "Find Web Info" gains a Discogs source (official API). Enter a free personal
  token in the dialog (discogs.com → Settings → Developers); lookups match
  tracks release-side and fill artist / album / year / cover art.
- Rate-limit friendly: one search call plus detail fetches for the top three
  releases only; without a token the source returns nothing and says so.

## 1.8.35 (build 121) — full song names + bar alignment
- Library rows and the player-bar title use the full available width; names
  that still don't fit scroll sideways (deck-style marquee) instead of "…".
- Band title extends to the band-end line (VU start); artist stays right-aligned.
- Slider knob tinted the same cyan as the transport buttons.

## 1.8.34 (build 120) — artwork card matched to reference
- The card left of the player bar is now the reference's large mid-grey
  rounded card with a light note (placeholder state); real cover art fills
  the same slot when a track with artwork plays.

## 1.8.33 (build 119) — bar matched to the 005 reference
- One bordered panel now contains the deck readout AND the VU grid (artwork
  thumb stays outside the panel), compact ~96 pt height like the reference.
- Four transport keys (A-B key removed from the bar; the A-B repeat engine
  stays available), recessed slider box after FRAMES.
- VU grid keeps its numeric scale row, zone colours, L/R badges and centre dot.

## 1.8.32 (build 118) — pixel-measured deck panel
- Player panel rebuilt as an absolute-positioned layout: every key, digit,
  label and the slider placed by coordinate measured from the adjusted
  reference (003.png), because SwiftUI auto-spacing kept inverting group
  gaps. Pixel-measured gaps now match the reference within a few pixels
  (TRACK→MIN 22px vs 20 target, SEC→FRAMES 19 vs 18, tight MIN:SEC colon).
- Panel size stays locked; window floor unchanged.

## 1.8.31 (build 117) — reference-exact bar + locked size
- Player bar follows the adjusted reference (003.png): four-key transport row
  (prev / play / next / stop) with the A-B repeat key under the play key;
  readout groups `TRACK`, tight `MIN:SEC` pair with the colon inside,
  `FRAMES`, labels under each group, TOTAL TIME above the colon.
- **Locked panel size** (452x108) plus an 860x560 window floor: resizing the
  window shrinks the VU area only — the deck panel can never collapse or
  overlap again (the 004.png regression).

## 1.8.30 (build 116) — deck-panel readout spacing per reference
- Readout rebuilt as separate labelled columns — TRACK | MIN : SEC | FRAMES —
  with each label under its own digit group and TOTAL TIME above the colon,
  matching the supplied deck-panel reference 1:1.
- Two-row key grid like the reference: prev / play / next on top; stop,
  A-B repeat and repeat-track below (A-B: press to mark A, again at B to loop;
  repeat-track replays the current track instead of chaining).

## 1.8.29 (build 115) — DECK.svg deck-panel player bar
- Player bar rebuilt in the vector deck-panel style you supplied (DECK.svg):
  dot-matrix title band, glyph transport buttons in rounded keys, and
  seven-segment readouts — TRACK nn plus TOTAL TIME MIN:SEC:FRAMES — with the
  artwork's labels, cyan segments on near-black.
- Track number now tracked per play (position in the open album / library order).

## 1.8.28 (build 114) — recorded badge + deck-LCD player bar
- **Recorded-to-disc badge**: your cd_icon artwork (bundled as recorded-icon.png)
  shows on an album card and on song rows once that song has been recorded to a
  MiniDisc — either because a transfer of it completed, or because its title
  matches a track on a mounted Hi-MD disc. Persisted in Application Support.
- **Player bar restyled as an MD-deck display**: near-black LCD panel with cyan
  monospaced uppercase title and time readouts around the transport controls,
  matching the deck's front-panel look you asked for.

## 1.8.26 (build 112) — deck-play evidence + observable play window
# MDForge changelog

## 1.8.27 (build 113) — verified deck play + row-tap playback
- **Normal-MD deck play verified**: play success is reported only when the
  deck's playhead actually moves (two samples 1.2 s apart). A frozen playhead
  gets one automatic stop→set-track→play retry, then an explicit
  "play ACKed but the deck never started (playhead frozen)" error with the raw
  libnetmd code. The status line / Log tab now distinguish "playhead
  confirmed", a deck refusal with its exact error + code, and the frozen case.
- Normal-MD audio is deck-side only (never crosses USB): if the log confirms
  play but nothing is heard, check the deck display, headphone jack and deck
  volume — Mac speakers can never carry it.
- Normal-MD TOC rows are tap-to-play (same as the Play button); Hi-MD Disc
  rows: tap the live row to pause/resume, any other row switches straight to
  it; removed a duplicate tap handler that could swallow Disc-list clicks.
- New headless QA hook `--switchprobe <a> <b>`: proves switching while
  playing needs no Stop-then-Play.

## 1.8.26 (build 112) — deck-play evidence + observable play window
- `--deckplay` trace (run on hardware 2026-12-08): TOC, set-track (0x50) and
  play (0xC3/0x75) all return ACCEPTED from the MZ-RH1 — the USB path and the
  playback commands are proven good end to end.
- The probe now holds a 10 s play window with hints (watch the deck display,
  headphones in the jack) instead of stopping after 1.5 s, so USB-initiated
  playback can be observed and heard.

## 1.8.25 (build 111) — deck-play diagnostics
- On-screen status line in the Normal-MD view shows the last deck command
  result (ACK or the deck's exact error) without opening the Log tab.
- Terminal probe `MDForge --deckplay [track]`: connects, prints the TOC,
  runs set-track+play with the libnetmd exchange at DEBUG level, then stops —
  a refusing deck answers verbatim instead of staying silent.

## 1.8.24 (build 110) — deck-play hardening + switch-on-select
- **Normal-MD deck playback hardened**: set-track → 150 ms settle → play, one
  retry with a longer settle on NAK, USB lock around TOC/play/transport so the
  2 s device poll can't interleave with a command, and exact deck error strings
  logged to the app Log tab.
- **Switch-on-select**: while a playback session is active, plain-clicking
  another song in the Library or the Hi-MD Disc tab plays it immediately —
  no Stop-then-Play dance (shift/cmd-click still select-only).

## 1.8.23 (build 109) — universal app binary restored
- 1.8.22's packaged app binary was arm64-only (the helpers were universal);
  the x86_64 slice was missing because the pack step rebuilt the app for the
  host arch without re-lipo-ing. 1.8.23 ships the app as a true universal
  binary again — same features, including Normal-MD disc mode.

## 1.8.22 (build 108) — Normal-MD disc mode back
- The Disc tab now handles **Normal MD** discs too: when the deck is connected
  in NetMD mode with a disc inserted, the tab lists the disc TOC — track
  numbers, titles, durations and SP/LP2/LP4 encoding — read over USB with
  `netmd_get_track_info`.
- Deck-side transport in the Disc tab: Prev / Play / Pause / Stop / Next, plus
  a per-track **Play** that jumps the deck to that track and starts it.
- Honest limitation stated in the UI: Normal-MD audio is **not** streamed over
  USB (NetMD protocol limitation), so Normal-MD tracks play on the deck itself
  (headphone/line out); Hi-MD discs remain file-based and play in the Mac
  player as before.

## 1.8.21 (build 107) — UNIVERSAL build (Apple Silicon + Intel)
- App binary, `himdcli`, `mdlame`, `atrac3p-enc` and `ffmpeg-lite` are now
  **universal (arm64 + x86_64)**, minimum macOS 13.0 on both slices — one pack
  runs on every supported Mac.
- x86_64 slices built by cross-compiling the whole dependency tree
  (glib/pcre2/libffi/libmad/libsndfile/json-c/libgcrypt/libusb) and every
  helper; ffmpeg's configure needed `--cpu=x86_64` (it otherwise picked NEON
  from the build host's `uname -m`).
- Known gap: `atrac-encode` (NetMD LP2/LP4, Rust) has no x86_64 slice — those
  two modes remain Apple-Silicon-only in this pack; everything else is universal.

## 1.8.20 (build 106) — old-macOS build, complete
- **Every bundled binary now targets macOS 13.0 (Monterey) minimum.** Previously
  `himdcli`, `mdlame`, `atrac3p-enc` and `ffmpeg-lite` carried no minimum-version
  floor (built against the macOS 27.2 SDK), so older macOS refused to load them.
- `ffmpeg-lite` rebuilt from the vendored tree with its original configuration —
  including the Sony ATRAC decoders (atrac1/atrac3/atrac3p/atrac9) used for
  in-app playback of disc dumps — at min macOS 13.0.
- Release published on the public repo with the RH1 test pack attached.

## 1.8.19 (build 105) — old-macOS build, stage 1
- `himdcli` (signing + diagnostics), `mdlame` (MP3 encoder) and `atrac3p-enc`
  (ATRAC3+ encoder) rebuilt with `-mmacosx-version-min=13.0`.
- `atracdenc` build fix: the PCM-I/O link line referenced `SNDFILE_LIBRARIES`
  (never populated by the find module) instead of `SNDFILE_LIBRARY`, so
  libsndfile never reached the linker; architecture list is now controllable
  via `-DMDFORGE_AT3_ARCHS` (default keeps the project's universal setting).

## 1.8.18 (build 104)
- Mode picker trimmed to the six supported modes: SP / LP2 / LP4 / MP3 /
  Hi-MD SP / Hi-MD LP.
- "Erase / format the disc" merged into one group with a Normal-MD / Hi-MD
  choice; Hi-MD fast-write against a Normal-MD disc now explains why it cannot
  work instead of grey-ing out silently.

## 1.8.17 (build 103)
- Extra bitrate choices available in an expandable menu (kept Codable/CLI
  compatible while hidden from the main picker).

## 1.8.16 (build 102)
- Hi-MD re-format support, MP3 labelling, playback toggles.

## 1.8.15 (build 101)
- Queue counter (tracks / total time / done), shift-click range select and
  Select All / Clear in the library list.
- Hi-MD space guard: recording stops and falls through to auto-sign when the
  disc runs out; Hi-MD disc rename restored.

## 1.8.14 (build 100)
- Auto-sign: Hi-MD ATRAC recordings are signed for deck playback automatically
  (toggleable, on by default).

## 1.8.13 (build 99)
- The deck's ATRAC playback gate (bit 0x08 in the track codec-info record) is
  written by the uploader, so new tracks play without a manual patch.

## 1.8.8 (build 94)
- Track keys: each track now stores a real random wrapped key (MgrCK) instead
  of zeros — fixes the deck's "Audio File Error" on ATRAC3+ tracks. Added
  `himdcli verifymacs` for offline MAC verification against the deck's
  key derivation.

## Known limitations (1.8.20)
- Intel (x86_64) slices are not included yet; the pack is Apple Silicon with
  macOS 13.0 minimum. Universal build pending.
- Deck-side Hi-MD *format* remains impossible over USB from macOS (deck-only
  operation); Normal-MD erase works over USB.