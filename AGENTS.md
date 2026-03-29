# AGENTS.md

This file describes the architecture, constraints, and conventions for AI agents (Claude, Copilot, Cursor, etc.) working on the Handstand AI codebase.

---

## Project overview

Handstand AI is a **single-file, fully client-side** browser application that detects and scores handstand posture in real time. There is no backend, no server, and no API keys required. Everything runs in the browser via MediaPipe Pose (WebAssembly).

The entire application lives in `handstand-detector.html`. All logic — pose detection, angle computation, UI rendering, skeleton drawing — is contained in that one file.

---

## Architecture constraints

### Non-negotiable rules

- **No backend.** Do not introduce a server, WebSocket, or API endpoint. The design decision to stay client-side is intentional (offline use, zero cost, easy deployment).
- **No external API keys.** Do not add Gemini, OpenAI, or any cloud AI calls. Feedback must be generated from local geometric data only.
- **Single file.** Keep everything in `handstand-detector.html`. Do not split into separate `.js`, `.css`, or component files unless the user explicitly asks for a build-tool setup.
- **CDN allowlist.** External scripts may only load from `cdn.jsdelivr.net` or `cdnjs.cloudflare.com`. Do not add scripts from other origins — browsers will block them due to CSP.

### MediaPipe

- The `Pose` instance is created once at startup in `initPose()`. Do not move it inside a per-frame function or recreate it on mode switches.
- Always call `pose.send({ image: <element> })` — never pass raw pixel data or a blob.
- The model files are loaded from `https://cdn.jsdelivr.net/npm/@mediapipe/pose/`. Do not change this path.
- `modelComplexity: 1` is the current setting (balanced speed/accuracy). `0` is faster but less accurate; `2` is more accurate but slow on low-end devices.

---

## Detection logic

### Coordinate system

MediaPipe returns landmarks in **normalized image coordinates** where `(0,0)` is top-left and `(1,1)` is bottom-right. Y increases downward. This matters for inversion detection.

### Inversion check

```js
const isInverted = nose.y > avgAnkleY;
```

When a person is upside down, their nose appears lower in the image (larger Y) than their ankles. Do not change this logic to use Z or world coordinates — it works correctly with 2D image coords.

### Angle computation

All angles use the **law of cosines**, not `atan2`. The function signature is:

```js
angleDeg(A, B, C) // returns angle at vertex B, in degrees
```

Do not replace this with a simpler atan2 approximation — the law of cosines handles all edge cases including near-collinear points.

### Alignment score weights

| Component | Weight | Target |
|-----------|--------|--------|
| Body line (shoulder→hip→ankle) | 50% | 180° |
| Arm line (hip→shoulder→wrist) | 30% | 180° |
| Ankle deviation from wrist X | 20% | 0 deviation |

Do not change these weights without updating the coaching tips and status thresholds accordingly.

### Status thresholds

| Status | Condition |
|--------|-----------|
| `not_detected` | not inverted |
| `entering` | inverted, score < 0.50 |
| `handstand` | score 0.50–0.75 |
| `good` | score 0.75–0.90 |
| `excellent` | score > 0.90 |

---

## Skeleton drawing

- Uses the official 35-connection MediaPipe POSE_CONNECTIONS list defined in the `POSE_CONNECTIONS` array. Do not shorten or approximate this list.
- Canvas is CSS-transformed `scaleX(-1)` for selfie/mirror view. Drawing coordinates do not need to be manually flipped — the transform handles it.
- Landmarks with `visibility < 0.3` are skipped to avoid drawing ghost joints.
- Wrist joints (indices 15 and 16) get special treatment: cyan fill, 6px radius, glow ring. These are the handstand base points.

---

## UI conventions

### Colors

Each status has a fixed color used consistently across the ring, badge, bars, and skeleton:

```js
const STATUS_COLORS = {
  not_detected: '#8888a0',
  entering:     '#f5a623',
  handstand:    '#5a9cf5',
  good:         '#4ddc9e',
  excellent:    '#c084fc',
};
```

Do not change these without updating all references (ring, badge, bottom bar, skeleton, angle bars).

### Fonts

- `DM Mono` — all numeric readouts, labels, badges, monospaced UI elements
- `DM Sans` — body text, coaching tips, prose

### Alignment ring

The ring uses SVG `stroke-dashoffset` on a circle with `r=65`, so circumference = `2π × 65 ≈ 408`. The offset formula is:

```js
const offset = 408 * (1 - alignment_score);
```

If you change the ring radius, update the circumference constant accordingly.

---

## Mode switching

| Mode | Video element | Canvas transform |
|------|---------------|-----------------|
| Live (webcam) | `video` element with `srcObject` | `scaleX(-1)` (mirror) |
| Upload image | `img` element | `scaleX(-1)` |
| Upload video | `video` element with `src` | `scaleX(-1)` |

When switching from upload back to live, always call `stopCamera()` first to release the stream before reassigning `srcObject`.

---

## What agents should and should not do

### Safe to modify
- Coaching tip copy in the `TIPS` object
- Status color values in `STATUS_COLORS`
- Alignment score weights (as long as they sum to 1.0)
- Status threshold values
- Visual styling (CSS variables, fonts, layout)
- Adding new metric cards to the sidebar
- `modelComplexity` setting (0, 1, or 2)

### Requires care
- `POSE_CONNECTIONS` — only modify if MediaPipe updates their official list
- `angleDeg()` — law of cosines must be preserved; do not simplify
- `onPoseResults()` — this is the critical hot path; keep it lean
- Canvas sizing and the `scaleX(-1)` transform chain

### Do not do
- Add a backend, WebSocket, or server-side inference
- Replace MediaPipe with a different pose model without full testing
- Add API calls to external AI services
- Split the file into multiple files (unless building a full Vite/React port)
- Use `localStorage` or `sessionStorage` (not needed and adds complexity)
- Add authentication or user accounts

---

## Adding new features — guidelines

**New angle metric:** Add computation in `analyzeHandstand()`, return it in the `angles` object, add a row in the angles section HTML, and wire up the bar and value elements in `updateUI()`.

**New status level:** Add to the `STATUS_COLORS` map, the `labels` object in `updateUI()`, the `TIPS` object, and adjust the threshold logic in `analyzeHandstand()`.

**New mode (e.g. record session):** Add a button to `#mode-switch`, handle it in the mode button event listeners, and make sure `stopCamera()` is called before switching away from live.

**Performance tuning:** Lower `modelComplexity` to `0` for faster inference on weak hardware. Consider throttling `pose.send()` calls with a frame skip counter if CPU usage is too high.
