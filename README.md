# guest.lol — Gorilla Tag Lipsync

A static browser app using the supplied `Gorilla_IK_Rig.glb` as a rotatable 3D avatar preview. It places the supplied face artwork on the rig and animates a mouth-only texture crop positioned below the nose in response to local audio/video.

## Run it

Open the GitHub Pages URL, or serve this directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. Three.js and its GLTF/OrbitControls loaders are loaded from jsDelivr.

## Features

- Drag to rotate the supplied Gorilla IK rig; reset the preview camera. Headphone and bow-tie cosmetics are hidden, while the gorilla mesh and original materials remain intact.
- Play local audio or video; audio-level analysis selects among the supplied cropped mouth poses.
- Export the rendered model preview with source audio as one `.webm` video file. The downloaded file does not include the GLB, images, source media, or site files.
- No server upload, backend, or tracking.

Lip-sync is amplitude-based, so it reacts to loudness rather than detecting individual phonemes. Browser support for WebGL and MediaRecorder is required for 3D preview and video export.
