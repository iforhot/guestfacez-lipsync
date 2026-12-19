# Gorilla Tag Face Animator

Single-page browser app that composites and animates Gorilla Tag 2D face textures in real time.

**Live:** https://iforhot.github.io/guestfacez-lipsync/

## Features

- **Auto-loads** all assets from `assets/supplied/` when hosted on GitHub Pages (no ZIP needed)
- Drop a ZIP or individual PNGs to add more faces
- **Animation modes**
  - BoltTalking — base face + independent eye blink (`eye0`–`eye4`) + volume-synced mouth (`silent` / `mouth0`–`mouth9`)
  - Talking sequences `0`–`10` and `1.0`–`10.0`
  - Static base face
- **Web Audio lip-sync** — live microphone or uploaded audio
  - Sensitivity + Noise Gate sliders
  - Manual mouth frame override
- Randomized auto-blink + “Blink Now” button
- Layer stack: Background → Base Face → Eyes → Mouth → Glow Overlay → Addables
- Background: transparent / green screen / blue screen / black / white
- Nearest-neighbor pixel rendering
- Export: PNG frame or live video (MP4 on Safari, WebM on Chrome)
- Resolution: 256 / 512 / 1024

## Local run

```sh
python3 -m http.server 8000
```

Open http://localhost:8000

## Assets

All face textures live under `assets/supplied/`:

- `BoltTalking/` — layered face, eyes, mouths
- `Gorilla tag talking faces/` — full-face lip-sync sequences
- `GorillaTagFaces/` — static base faces
- `Glowing eyes/` — full-canvas glow overlays
- `addables/spreadsheets/` — toggleable icons
