# guest.lol — Gorilla Tag Lipsync

A static browser app that uses the supplied Gorilla Tag face skins and talking assets directly. All non-Bolt face skins use the supplied open-eye Gorilla talking-face frames, clipped below the nose; Bolt faces use their matching `BoltTalking/mouth0–9` overlays.

## Run it

Open the GitHub Pages URL, or serve this directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- Select among the supplied Gorilla Tag face skins.
- Play local audio or video; all non-Bolt faces use the supplied open-eye talking frames, while Bolt faces use their own mouth overlays. Face poses update at 15 fps; MP4 export is captured at 30 fps with source audio.
- Adjust the mouth cut line and sensitivity. The optional printed-mouth cover is off by default to preserve the supplied skin; the eyes remain fixed and do not change with audio.
- Download only the generated `.mp4`; source media and project assets are not included.
- No 3D model, backend, media upload, or tracking.

Lip-sync is amplitude-based, so it reacts to loudness rather than detecting individual phonemes. Browser support for Canvas capture and MP4 MediaRecorder is required for video export.
