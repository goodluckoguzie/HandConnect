# HandConnect

Browser-based real-time hand tracking with a neon rainbow string effect — inspired by [HandConnect Web Interface](https://blog.akshatcodes.com/blog/handconnect-web-interface-mediapipe-hand-tracking).

Uses your webcam + [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) entirely in the browser. No backend, no install.

## Run locally

Camera access requires a local server (or HTTPS). From this folder:

```bash
python3 -m http.server 5500
```

Then open [http://localhost:5500](http://localhost:5500) in Chrome.

1. Click **Enter Experience**
2. Allow camera access
3. Raise **both hands** into view — rainbow lines connect your fingertips
4. Pinch thumb + index for a shockwave
5. Switch themes at the bottom (Rainbow, Cyberpunk, Lava, Ocean, Galaxy)

## Features

- Real-time hand landmark detection (up to 2 hands)
- Gradient neon lines between fingertips
- Lightning arcs when fingertips are close
- Pinch gesture shockwaves + audio hum
- Matrix-style background that reacts to hand speed
- Theme switcher

## Stack

- Vanilla HTML / CSS / JavaScript
- MediaPipe Hands + Camera Utils (CDN)
- HTML5 Canvas + Web Audio API
