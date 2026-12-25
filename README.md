# Merry Christmas 3D — Hand Gesture Experience

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-16a34a?style=flat-square&logo=githubpages&logoColor=white)](https://hnit3107.github.io/merry-christmas/)
[![Three.js](https://img.shields.io/badge/Three.js-0.160-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-HandLandmarker-0097A7?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
[![License: MIT](https://img.shields.io/badge/License-MIT-d4af37?style=flat-square)](LICENSE)

An interactive 3D Christmas tree rendered with **Three.js / WebGL** and controlled in real time using webcam **hand gestures** via **MediaPipe**. Morph the particles into a 3D heart, scatter the scene to browse mystery gift cards, play looping short videos, switch visual themes, and unlock a secret greeting card.

**[Try the Live Demo →](https://hnit3107.github.io/merry-christmas/)**

---

## Highlights

- **Single-pass WebGL particle engine** — 3D Christmas tree, warm glowing star topper & halo, 4-point star glints, twinkling GPU snow, and confetti/fireworks FX.
- **Real-time hand-gesture tracking** — powered by `@mediapipe/tasks-vision` (`HandLandmarker`) running directly in the browser with a live landmark overlay.
- **3 switchable color themes** — **Classic Gold & Red**, **Frozen Ice**, and **Pastel Pink**.
- **6 mystery video gift cards** — lazy-loaded looping short videos (`videos/video-01.mp4` .. `video-06.mp4`) with progress tracking.
- **Secret Ending Greeting Card** — automatically unlocks once all 6 gift cards are opened.
- **Built-in vinyl music player** — smooth, uninterrupted HTML5 background audio (`audio/bgm.mp3`).
- **Desktop & mobile friendly** — responsive framing, touch/mouse orbiting, compact bottom mode bar, and HUD toggle (`H`).

---

## Controls

| Input | Action |
| :--- | :--- |
| `✊` Closed Fist | **Tree Mode** — assemble the 3D Christmas tree |
| `🫶` Two-Hand Heart | **Heart Mode** — morph particles into a 3D heart |
| `🖐️` Open Palm | **Scatter Mode** — burst & rotate to browse gifts |
| `👌` Two-Finger Pinch | **Open Gift** — reveal the currently focused mystery video card |
| `✌️` Peace Sign (2 Fingers) | **Next Gift** — jump to the next mystery gift |
| Mouse / Touch | Drag to orbit, click gift cards to open, or use the bottom mode bar |
| `H` key | Toggle UI overlay visibility |

---

## Tech Stack

- **3D Rendering:** [Three.js](https://threejs.org/) (`0.160.0`) + custom WebGL shaders
- **Hand Tracking:** [@mediapipe/tasks-vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) (`0.10.3`)
- **Core:** Vanilla HTML, CSS, JavaScript (ES Modules via `importmap`)
- **Media:** Native HTML5 `<audio>` and lazy-loaded `<video>` elements
- **Hosting:** GitHub Pages

---

## Project Structure

```text
merry-christmas/
├── index.html          # Self-contained 3D scene, shaders, gesture tracking & UI
├── audio/
│   └── bgm.mp3         # Background music track
├── videos/
│   └── video-01.mp4 .. video-06.mp4   # 6 looping mystery gift videos
├── LICENSE
└── README.md
```

---

## Run Locally

Webcam access and ES modules require serving the files over HTTP (opening `index.html` via `file://` will block them):

```bash
# Clone the repository
git clone https://github.com/hnit3107/merry-christmas.git
cd merry-christmas

# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx serve .
```

Then open `http://localhost:8000` in a modern browser and allow camera access to enable hand-gesture controls.

---

## Author & License

Built by **[3107](https://github.com/hnit3107)** · Released under the [MIT License](LICENSE).
