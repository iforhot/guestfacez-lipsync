# guest.lol — Gorilla Tag Lipsync

A static browser app with a 2D pixel-art face preview, built from the supplied Gorilla Tag face assets. The eyes and rest of the face stay fixed while the mouth-only crop beneath the nose changes with local audio/video playback.

## Run it

Open the GitHub Pages URL, or serve this directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- 2D pixel-art face preview using supplied sprites and a mouth-only animation.
- Play local audio or video; audio-level analysis selects among cropped mouth poses.
- Export the animated 2D face with source audio as one `.webm` video file. The download contains no project or source files.
- No 3D model, backend, media upload, or tracking.

Lip-sync is amplitude-based, so it reacts to loudness rather than detecting individual phonemes. Browser support for Canvas capture and MediaRecorder is required for video export.
