# guest.lol — Gorilla Tag Lipsync

A self-contained browser demo that animates the supplied Gorilla Tag-inspired face frames in response to local audio or video playback.

## Run it

Open `index.html` in a modern browser, or serve this directory locally (recommended for consistent media permissions):

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- Upload an audio or video file and play it locally in the page.
- Web Audio API analyser uses the supplied Gorilla Tag full-face frames or composes the supplied Bolt face and mouth sprites in real time.
- Sensitivity control and live input-level meter.
- No backend, upload, or tracking.

This is amplitude-based lip sync: it reacts to loudness, not speech phonemes, so it does not form specific syllables. The canvas uses pixelated rendering, matching the sprite-based approach in the earlier example. All supplied PNGs remain preserved under `assets/supplied/`.
