# Swara Lab (browser page)

Open the page: https://mangeshsonawane.github.io/swaralab/

Find Sa, shift pitch, change speed and draw the pitch curve of a recording, all inside the browser. Nothing is uploaded: audio stays on your device. Works on Android Chrome, including microphone recording.

This repository holds only the built page (`index.html`, current version in the page footer).

## Third-party software inside the page
- Essentia.js (AGPL-3.0): pitch tracking and tonic detection
- Rubber Band Library (GPL-2.0-or-later): pitch shifting
- LAME via wasm-media-encoders (LGPL / MIT): MP3 output
- Plotly.js (MIT): plots
