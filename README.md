# Vison Portal

Hand-tracking 3D mystical portal — Three.js + MediaPipe

A browser-based experience inspired by Doctor Strange. Draw a circle of fire with your hand, then move and zoom a glowing rune portal using your laptop webcam. No install, no backend — clone the repo, start a local server, allow the camera.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-4285F4?style=flat&logo=google&logoColor=white)

**Repo:** [github.com/saadixsd/vison-portal](https://github.com/saadixsd/vison-portal)

---

## Quick start (run it locally)

Opening the HTML file directly (`file://`) will **not** work. The browser blocks the camera and CDN scripts unless the page is served over `http://localhost` or HTTPS.

```bash
git clone https://github.com/saadixsd/vison-portal.git
cd vison-portal
python3 -m http.server 8000
```

Then open **[http://localhost:8000/dr_strange.html](http://localhost:8000/dr_strange.html)** in Chrome, Edge, or Firefox, and click **Allow** when asked for the camera.

That is the whole setup. No `npm install`, no build step.

---

## What it does

- Uses your **webcam** and [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) to track both hands in real time.
- Renders a **3D portal** with slow-rotating rune wheels, gold rims, bloom, and fire particles ([Three.js](https://threejs.org/)).
- **Open** — show both hands, then draw a circle in the air with your **right index finger**. Fire follows the path; when the circle closes, the portal forms and the drawing-fire fades.
- **Right hand** — move and tilt your palm to position the portal (after it is open).
- **Left hand** — pinch thumb + index to zoom (pinch in = larger, spread = smaller).

All processing stays in your browser. The camera is used only for hand tracking — nothing is recorded or sent to a server.

---

## Run it on your laptop

### 1. Get the project

**Clone with Git (HTTPS)**

```bash
git clone https://github.com/saadixsd/vison-portal.git
cd vison-portal
```

**Clone with SSH** (if you use an SSH key with GitHub)

```bash
git clone git@github.com:saadixsd/vison-portal.git
cd vison-portal
```

**Download as ZIP**

1. Go to [https://github.com/saadixsd/vison-portal](https://github.com/saadixsd/vison-portal)
2. Click **Code → Download ZIP**
3. Unzip the folder and open a terminal inside it

### 2. Start a local server

From inside the `vison-portal` folder, pick **one**:

**Python 3** (pre-installed on most Mac / Linux machines)

```bash
python3 -m http.server 8000
```

**Windows** (if `python3` is not found)

```bash
py -m http.server 8000
```

**Node.js**

```bash
npx serve .
```

**VS Code / Cursor**

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click `dr_strange.html` → **Open with Live Server**

### 3. Open it in the browser

| How you started it | URL to open |
|--------------------|-------------|
| Python | [http://localhost:8000/dr_strange.html](http://localhost:8000/dr_strange.html) |
| `npx serve` | The URL it prints, then `/dr_strange.html` (e.g. `http://localhost:3000/dr_strange.html`) |
| Live Server | Opens automatically |

Use **Chrome, Edge, or Firefox** (latest). Safari can be picky with webcam + WebGL.

### 4. Allow the camera

When the browser asks, click **Allow**. If you skipped it, click the camera icon in the address bar and enable the camera for `localhost`.

### 5. Use your hands

| When | What to do |
|------|------------|
| **Open** | Show both hands, then draw a **medium circle** with your **right index finger**. Fire trails the path; the portal appears when the circle closes. |
| **Move** | **Right palm** — move and tilt. The portal follows. |
| **Zoom** | **Left hand** — pinch thumb + index (pinch in = zoom in, spread = zoom out). |
| **Reset** | Drop both hands for a few seconds. The portal fades and you can draw a new one. |

**Tips**

- Good lighting, both hands in frame
- Sit about an arm’s length from the camera
- Draw a medium circle, not a tiny scribble
- Stay on `http://localhost:...` so the camera is allowed

---

## Requirements

| Requirement | Details |
|-------------|---------|
| Browser | Chrome, Edge, or Firefox (latest) |
| Webcam | Built-in or external |
| Camera permission | Must be granted for the page |
| Server | Serve over `http://localhost` or HTTPS — not `file://` |
| Internet | Needed on first load to fetch Three.js and MediaPipe from the CDN |

---

## Project structure

```
vison-portal/
├── dr_strange.html   # The entire app (HTML + CSS + JS)
├── README.md         # This file
└── .gitignore
```

Everything lives in a single HTML file — no build step, no packages to install.

---

## Tech stack

| Layer | Technology |
|-------|------------|
| 3D & effects | Three.js, EffectComposer, UnrealBloomPass |
| Hand tracking | MediaPipe Hands |
| Camera | Browser `getUserMedia` API |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Camera not working | You must be on `http://localhost:...`, not `file://` |
| "Camera access denied" | Allow camera for localhost in the browser site settings |
| Hands not detected | Better lighting; keep both hands clearly in frame |
| Portal won’t open | Both hands visible, then a medium circle with the right index finger |
| Blank screen | Check internet (CDN scripts need to load) |
| Portal not moving | Open it first, then use the **right** palm; the Right indicator dot should be lit |
| Zoom not working | Portal must be open; pinch with the **left** hand |

---

## License

MIT — use and modify freely.

---

**Author:** [Saad K](https://github.com/saadixsd) · [Xenora](https://www.xenoraai.com)
