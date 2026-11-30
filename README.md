# guest.lol — Gorilla Tag Lipsync

A static browser app that uses the supplied Gorilla Tag face skins and original `BoltTalking/mouth0–9` overlays directly. It does not modify the source texture files: the selected skin stays fixed and the supplied mouth overlay is clipped below the nose.

## Run it

Open the GitHub Pages URL, or serve this directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- Select among the supplied Gorilla Tag face skins.
- Play local audio or video; audio-level analysis selects one of ten original supplied mouth overlays. Face poses update at 15 fps; the exported `.webm` is captured at 30 fps with source audio.
- Adjust the mouth cut line and sensitivity. The optional printed-mouth cover is off by default to preserve the supplied skin; the eyes remain fixed and do not change with audio.
- Download only the generated video; source media and project assets are not included.
- No 3D model, backend, media upload, or tracking.

Lip-sync is amplitude-based, so it reacts to loudness rather than detecting individual phonemes. Browser support for Canvas capture and MediaRecorder is required for video export.
