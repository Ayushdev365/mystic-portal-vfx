# Mystic Portal Engine v3 — AI Cinematic Magic OS

A browser-based, real-time cinematic magic experience powered by **webcam hand & face tracking**. Cast spells with your hands, summon portals, raise shields, and speak voice commands to an AI assistant — all running client-side with no backend required.

![status](https://img.shields.io/badge/status-stable-brightgreen) ![type](https://img.shields.io/badge/type-single--file%20app-blue) ![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## ✨ Features

- **Hand-tracked spellcasting** via MediaPipe Hands (open palm, fist, pinch, circular motion, swipe)
- **Face-reactive magic** via MediaPipe FaceMesh (intense stare → cosmic mode, mouth open → energy pulse, brow raise → rune activation)
- **Voice-controlled AI assistant** using the Web Speech API — speak commands like *"open portal"*, *"activate shield"*, *"enter multiverse mode"*
- **Cinematic visual effects**: dimensional portals, energy shields, lightning, particle systems, bloom-style glow, rune circles
- **Dimensional Meta World** — a full cosmic-environment transition triggered by a two-hand spread→pull→push gesture
- **Nano Armor HUD mode**, **Eternity cosmic mode**, **enemy combat encounters**, and **cinematic screen recording**
- Zero build step — a single self-contained `index.html` file

## 🚀 Quick Start

Voice recognition and the webcam **require a secure context** (HTTPS or `localhost`) — opening the file directly via `file://` will not work in most browsers.

### Option 1 — GitHub Pages (recommended)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to the `main` branch, root folder
4. Visit `https://<your-username>.github.io/<repo-name>/`

### Option 2 — Local development server

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .

# VS Code
# Install the "Live Server" extension and click "Go Live"
```

Then open `http://localhost:8000` in Chrome or Edge.

## 🎮 Controls

| Input | Action |
|---|---|
| ✋ Open palm | Summon aura energy |
| 👊 Fist | Particle explosion |
| 🤌 Pinch (hold + release) | Charge & release energy orb / blast |
| 🌀 Circular hand motion | Open dimensional portal |
| ⚡ Fast swipe | Energy slash |
| 🤲 Two hands spread → pull → push | Enter the Meta World |
| `Space` | Arcane surge burst |
| `M` / `E` | Enter / exit Meta World |
| `N` | Toggle Nano Armor mode |
| `C` | Spawn combat enemy |
| `R` | Start/stop recording |
| `T` | Toggle Eternity cosmic mode |
| `V` | Activate voice recognition |
| 🎙 Voice | "open portal", "activate shield", "fire energy blast", "activate nano armor", "enter multiverse mode", "activate Eternity", "start recording", "summon enemy", "clear" |

## 🛠 Tech Stack

- **MediaPipe** (`@mediapipe/hands`, `@mediapipe/face_mesh`, `@mediapipe/camera_utils`) — loaded via CDN, no install required
- **Vanilla JavaScript** — no framework, no bundler, no build step
- **Canvas 2D API** — all particle, portal, and shield rendering
- **Web Speech API** (`SpeechRecognition` + `SpeechSynthesis`) — voice commands and AI responses
- **MediaRecorder API** — in-browser cinematic clip recording

All dependencies are loaded from `cdn.jsdelivr.net` and `fonts.googleapis.com` at runtime — there is nothing to `npm install`.

## 🌐 Browser Support

Best experienced in **Google Chrome** or **Microsoft Edge** (desktop). Voice recognition (`webkitSpeechRecognition`) is Chromium-only; on other browsers the app still works fully via gestures, with voice gracefully disabled.

## 📁 Project Structure

```
.
├── index.html      # Entire application (HTML + CSS + JS, single file)
├── README.md       # This file
└── LICENSE         # MIT license
```

## ⚠️ Privacy

All camera, microphone, and tracking processing happens **entirely in your browser**. No video, audio, or tracking data is ever uploaded or sent to a server.

## 📄 License

MIT — see [LICENSE](LICENSE) for details.
