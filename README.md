# Sorcerer Supreme: 2-Hand Forge

Hand-tracking 3D forge (Dr. Strange style) – Three.js + MediaPipe

A browser-based hand-tracking experience inspired by Doctor Strange. Control a glowing, multi-layer mystical forge with your hands using your webcam—no installation required.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-4285F4?style=flat&logo=google&logoColor=white)

---

## Summary

- **What it is:** A single-page web app that uses your laptop’s camera and [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) to track both hands in real time.
- **What you see:** A 3D “forge” made of rotating rune circles and geometric layers (built with [Three.js](https://threejs.org/)), with bloom and particle effects.
- **How you control it:**
  - **Left hand:** Moves and tilts the forge (position and 3D rotation follow your palm).
  - **Right hand:** Pinch thumb and index finger together to compress energy (scale and glow intensity increase).

Everything runs in the browser; no backend or extra software needed.

---

## How to Use on Your Laptop

### 1. Get the files

Clone the repo (or download the project folder):

```bash
git clone https://github.com/saadixsd/sorcerer-supreme-forge.git
cd sorcerer-supreme-forge
```

### 2. Run a local server (recommended)

The app needs to run over **HTTP** (not `file://`) so the camera and scripts load correctly.

**Option A – Python 3**

```bash
# From the project folder
python3 -m http.server 8000
```

**Option B – Node.js (npx)**

```bash
npx serve .
```

**Option C – VS Code**

Install the “Live Server” extension, right‑click `dr_strange.html`, and choose “Open with Live Server”.

### 3. Open in the browser

- If you used Python: open **http://localhost:8000/dr_strange.html**
- If you used `npx serve`: open the URL it prints (e.g. **http://localhost:3000/dr_strange.html**)
- With Live Server, it will open automatically.

### 4. Allow camera access

When the page asks for camera permission, click **Allow**. The camera feed is used only for hand tracking and is not recorded or sent anywhere.

### 5. Use your hands

- **Left hand:** Move and rotate your palm to move and tilt the forge.
- **Right hand:** Pinch thumb and index to “compress” the energy (scale up and boost glow).

Works best in good lighting with both hands visible in frame.

---

## Requirements

- A modern browser (Chrome, Edge, or Firefox recommended).
- A webcam.
- Camera permission granted for the page.
- The page must be served over HTTP/HTTPS (see “Run a local server” above).

---

## Tech Stack

| Layer        | Technology |
|-------------|------------|
| 3D & effects | Three.js, UnrealBloomPass |
| Hand tracking | MediaPipe Hands |
| Camera       | `getUserMedia` (browser) |

---

## License

MIT. Use and modify as you like.

---

**Author:** [Saad K](https://github.com/saadixsd) · [Xenora](https://www.xenoraai.com)
