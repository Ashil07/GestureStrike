# Spatial Gesture Shooter 🖐️🔫

A single-file Augmented Reality (AR) shooter game built with **Three.js** and **Google MediaPipe Hands**.  
Transform your hand into a digital blaster using computer vision—no extra hardware required.

## 🎮 Controls

The game uses a single hand (Left or Right) for all interactions:

1.  **Aim**: Form a **"Pistol" gesture** (Index finger extended, other fingers curled).
    *   *Visual*: A laser sight will project from your index finger.
    *   *Assist*: The laser performs a "Magnetic Snap" when aiming near targets.
2.  **Fire**: Move your **Thumb** towards your Index finger base (MCP joint).
    *   *Visual*: Laser turns green, "hit" effects appear.
    *   *Trigger*: Similar to pulling a physical trigger.

## 🚀 Features

*   **Computer Vision Core**: Powered by MediaPipe Hands (v0.4) for real-time skeletal tracking.
*   **Performance Optimized**:
    *   Physics/Rendering runs at **60 FPS**.
    *   AI Inference runs at **30 FPS** (throttled) to prevent browser stutter.
*   **3D Spatial Audio**: Procedurally generated sound effects (Oscillators) for shooting and impacts.
*   **Zero-Crash Architecture**: Game loop waits for Neural Network initialization before starting.

## 🛠️ Tech Stack

*   **Three.js**: 3D Rendering Engine (Lights, Meshes, Raycasting).
*   **MediaPipe Hands**: Hand tracking ML pipeline.
*   **Vanilla JS**: No bundlers or build steps required.

## 📦 How to Run

Since this application uses the Camera and ES Modules, it must be served via a local web server (opening `index.html` directly will likely block the camera due to browser security policies).

### Option 1: VS Code Live Server (Recommended)
1.  Open the project folder in VS Code.
2.  Install the "Live Server" extension.
3.  Right-click `index.html` -> "Open with Live Server".

### Option 2: Python
If you have Python installed:
```bash
# Run in the project directory
python -m http.server 8000
```
Then open `http://localhost:8000`.

### Option 3: Node.js (http-server)
```bash
npx http-server .
```

## ⚠️ Troubleshooting

*   **Stuck on "Loading Models..."**: Ensure you have an active internet connection (models are loaded from CDN) and you have granted Camera Permissions in the browser.
*   **Jittery Aim**: Try improving your lighting. The computer vision works best in a well-lit room with high contrast between your hand and the background.
