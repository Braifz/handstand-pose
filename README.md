# 🤸 Handstand AI

Real-time handstand posture detection and scoring — runs entirely in your browser. No backend, no server, no API keys, no install.

![Status](https://img.shields.io/badge/status-stable-4ddc9e?style=flat-square) ![Offline](https://img.shields.io/badge/works-offline-7c6ff7?style=flat-square) ![No backend](https://img.shields.io/badge/backend-none-5a9cf5?style=flat-square)

---

## How it works

The app uses [MediaPipe Pose](https://google.github.io/mediapipe/solutions/pose.html) compiled to WebAssembly, which runs the full 33-landmark pose model directly in your browser. Each frame is analysed locally — nothing leaves your device.

Detection pipeline per frame:

1. **Inversion check** — is the person upside down? (nose Y > ankle Y in image coordinates)
2. **Body line angle** — shoulder → hip → ankle, targeting 180° (straight line)
3. **Arm line angle** — hip → shoulder → wrist, targeting 180° (arms overhead)
4. **Ankle deviation** — horizontal distance between ankles and wrists (targeting zero, i.e. ankles directly above wrists)
5. **Weighted alignment score** — body line 50%, arm line 30%, ankle deviation 20%
6. **Status classification** — five levels from `not_detected` through to `excellent`

---

## Features

- **Live camera mode** — real-time analysis at 20–30 fps via webcam
- **Upload mode** — analyse a saved photo or video clip
- **Skeleton overlay** — 35-connection pose skeleton drawn over the video feed; wrists highlighted in cyan as your base points
- **Alignment ring** — animated circular progress indicator showing your alignment score (0–100%)
- **Angle readouts** — live body line, arm line, and ankle deviation values with quality bars
- **Coaching tips** — contextual tips per status level, rotating every 8 seconds
- **FPS counter** — real-time model performance readout
- **Dark theme** — designed for use in a gym or practice space

---

## Status levels

| Status | Score | Colour | Description |
|--------|-------|--------|-------------|
| Not detected | — | Gray | No inverted person found |
| Entering | < 50% | Amber | Inverted but misaligned |
| Handstand | 50–75% | Blue | Recognisable handstand |
| Good form | 75–90% | Green | Solid technique |
| Excellent | > 90% | Purple | Near-perfect alignment |

---

## Prerequisites

- A modern browser: **Chrome 90+** or **Edge 90+** recommended (fastest WebAssembly performance)
- Firefox 90+ works but is noticeably slower on the pose model
- Safari 16+ works on macOS/iOS
- A webcam (for live mode) or a saved image/video file (for upload mode)
- Internet connection on first load (to download the MediaPipe model ~10 MB — cached after that)

No Node.js, Python, or any other runtime is required.

---

## Running the app

### Option 1 — Open directly (simplest)

Download `handstand-detector.html` and open it in Chrome or Edge.

> **Note:** Some browsers block `getUserMedia` on `file://` URLs. If your webcam doesn't start, use option 2 instead.

### Option 2 — Local server (recommended for live mode)

Serve the file over HTTP so camera permissions work reliably:

```bash
# Python (built in, no install needed)
python3 -m http.server 8080

# Then open:
# http://localhost:8080/handstand-detector.html
```

```bash
# Node (if you have it)
npx serve .

# Or
npx http-server . -p 8080
```

### Option 3 — Deploy to the web

Upload the single HTML file to any static host:

- [GitHub Pages](https://pages.github.com/) — push to a repo, enable Pages
- [Netlify Drop](https://app.netlify.com/drop) — drag and drop the file
- [Vercel](https://vercel.com/) — `vercel --prod` from the directory
- Any web server (Nginx, Apache, S3 static hosting, etc.)

No build step required. The file is self-contained.

---

## Usage

### Live mode

1. Open the app and click **Allow** when the browser asks for camera access
2. Stand back so your full body is visible — side profile gives the most accurate angles
3. Kick up into a handstand
4. Read your alignment score and coaching tips in the right panel

**Tips for best results:**
- Use a side-on view (camera at 90° to your body)
- Ensure good lighting — MediaPipe struggles in dark or back-lit conditions
- Keep at least 1.5 metres between you and the camera
- A plain, uncluttered background improves landmark tracking

### Upload mode

1. Click **UPLOAD** in the top bar
2. Click **↑ Choose image / video**
3. Select a photo (JPG, PNG, WebP) or video (MP4, MOV, WebM)
4. The pose analyser runs on the image immediately, or loops through the video

---

## Troubleshooting

### Camera permission denied

**Chrome/Edge:** Click the camera icon in the address bar → Allow → reload the page.

**Firefox:** Click the shield icon → Permissions → Camera → Allow.

**macOS:** System Settings → Privacy & Security → Camera → enable your browser.

**iOS Safari:** Settings → Safari → Camera → Allow.

If you're opening the file directly (`file://`), switch to a local server (see Option 2 above) — most browsers require HTTPS or localhost for camera access.

---

### Webcam not detected at all

- Check that no other application is using the camera
- Try a different browser
- On Windows, check Device Manager to confirm the camera is enabled
- On macOS, check System Settings → Privacy & Security → Camera

---

### Pose not detected / skeleton not showing

- Ensure your **full body is visible** in frame — MediaPipe needs to see head to feet
- Move further from the camera to get your whole body in shot
- Improve lighting — even, frontal light works best
- Avoid very dark clothing against a dark background

---

### Performance is slow / FPS is low

- Close other browser tabs and applications
- Switch to Chrome or Edge (fastest WebAssembly runtime)
- The model loads with `modelComplexity: 1` — if needed, open the HTML file and change this to `0` for faster but slightly less accurate tracking:

  ```js
  pose.setOptions({
    modelComplexity: 0,   // change from 1 to 0
    ...
  });
  ```

---

### App is stuck on "Loading pose model..."

- Check your internet connection — the model (~10 MB) downloads from jsDelivr on first use
- Try refreshing the page
- If jsDelivr is blocked on your network, you can self-host the MediaPipe model files and update the `locateFile` path in the code:

  ```js
  pose = new Pose({
    locateFile: (file) => `/your-local-path/mediapipe/pose/${file}`,
  });
  ```

---

## Project structure

```
handstand-detector.html    # The entire application — open this in a browser
AGENTS.md                  # Guide for AI agents working on this codebase
README.md                  # This file
```

---

## Customisation

All configuration lives in `handstand-detector.html`. Key values to tweak:

| What | Where in the file | Notes |
|------|------------------|-------|
| Score weights | `analyzeHandstand()` | body 50%, arm 30%, ankle 20% — must sum to 1.0 |
| Status thresholds | `analyzeHandstand()` | the `if/else` block after weight calculation |
| Model accuracy | `pose.setOptions()` | `modelComplexity` 0, 1, or 2 |
| Coaching tips | `TIPS` object | add/edit strings per status level |
| Status colours | `STATUS_COLORS` object | hex values used across all UI elements |
| Detection confidence | `pose.setOptions()` | `minDetectionConfidence`, `minTrackingConfidence` |

---

## Limitations

- **Side profile only** — the angle calculations assume a side-on view. Front-facing detection is geometrically ambiguous for body line analysis.
- **Single person** — MediaPipe Pose tracks one person at a time.
- **No temporal smoothing of the score** — the alignment score is computed per-frame and can fluctuate. Consider averaging over the last N frames if you need a steadier readout.
- **Lighting sensitive** — very dark environments or strong backlighting reduce landmark confidence.
- **No session recording** — results are not saved between sessions. Browser storage is intentionally not used to keep the app simple.

---

## Tech stack

| Component | Technology |
|-----------|-----------|
| Pose detection | [MediaPipe Pose](https://google.github.io/mediapipe/solutions/pose.html) (WASM) |
| Camera access | Web `getUserMedia` API |
| Skeleton rendering | HTML5 Canvas API |
| Angle computation | Law of cosines |
| UI | Vanilla HTML + CSS + JS |
| Fonts | DM Sans + DM Mono (Google Fonts) |
| CDN | jsDelivr |

No framework, no bundler, no build step.

---

## Licence

MIT — do whatever you like with it.
