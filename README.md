# Vison Portal

Hand-tracking 3D mystical portal — Three.js + MediaPipe

A browser-based experience inspired by Doctor Strange. Control a glowing, multi-layer rune forge with your hands using your laptop webcam. No install, no backend — just open a browser and allow camera access.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-4285F4?style=flat&logo=google&logoColor=white)

---

## What it does

- Uses your **webcam** and [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) to track both hands in real time.
- Renders a **3D portal / forge** with rotating rune circles, geometric layers, bloom glow, and particle effects ([Three.js](https://threejs.org/)).
- **Left hand** — move and tilt your palm to position and rotate the portal.
- **Right hand** — pinch thumb and index finger to compress energy (portal scales up and glow intensifies).

All processing happens locally in your browser. The camera feed is used only for hand tracking — nothing is recorded or sent to a server.

---

## Run it on your laptop

You need a **local web server**. Opening the HTML file directly (`file://`) will not work — the browser blocks the camera and external scripts in that mode.

### Step 1 — Get the project

**Option A: Clone with Git**

```bash
git clone https://github.com/saadixsd/vison-portal.git
cd vison-portal
```

**Option B: Download as ZIP**

1. Go to [https://github.com/saadixsd/vison-portal](https://github.com/saadixsd/vison-portal)
2. Click **Code → Download ZIP**
3. Unzip the folder and open a terminal inside it

### Step 2 — Start a local server

Pick **one** of these from inside the project folder:

**Python 3** (pre-installed on most Mac/Linux laptops)

```bash
python3 -m http.server 8000
```

**Node.js** (if you have Node installed)

```bash
npx serve .
```

**VS Code**

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click `dr_strange.html` → **Open with Live Server**

### Step 3 — Open in your browser

| How you started it | URL to open |
|--------------------|-------------|
| Python | [http://localhost:8000/dr_strange.html](http://localhost:8000/dr_strange.html) |
| `npx serve` | Use the URL it prints (e.g. `http://localhost:3000/dr_strange.html`) |
| Live Server | Opens automatically |

**Recommended browsers:** Chrome, Edge, or Firefox.

### Step 4 — Allow camera access

When prompted, click **Allow** so the app can use your webcam for hand tracking.

### Step 5 — Use your hands

| Hand | Action |
|------|--------|
| **Left** | Move and rotate your palm — the portal follows |
| **Right** | Pinch thumb + index finger — portal grows and glows brighter |

**Tips for best results**

- Use good lighting and keep both hands in frame
- Sit about an arm's length from the camera
- Use `localhost` on your laptop for reliable camera access

---

## Requirements

| Requirement | Details |
|-------------|---------|
| Browser | Chrome, Edge, or Firefox (latest) |
| Webcam | Built-in or external |
| Camera permission | Must be granted for the page |
| Server | Page must be served over `http://localhost` or HTTPS — not `file://` |
| Internet | Needed on first load to fetch Three.js and MediaPipe from CDN |

---

## Project structure

```
vison-portal/
├── dr_strange.html   # The entire app (HTML + CSS + JS)
├── README.md         # This file
└── .gitignore
```

Everything lives in a single HTML file — no build step, no dependencies to install.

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
| Camera not working | Make sure you're on `http://localhost:...`, not opening the file directly |
| "Camera access denied" | Check browser site permissions and allow camera for localhost |
| Hands not detected | Improve lighting; show both hands clearly to the camera |
| Blank screen | Check internet connection (CDN scripts need to load) |
| Portal not moving | Left hand must be visible; watch the **Left** indicator dot at the top |

---

## License

MIT — use and modify freely.

---

**Author:** [Saad K](https://github.com/saadixsd) · [Xenora](https://www.xenoraai.com)
