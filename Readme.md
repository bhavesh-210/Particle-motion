# ✋ Particle Motion

A real-time, gesture-controlled 3D particle system — built with Three.js and MediaPipe. Point your camera at your hand, and watch 3 million particles reshape themselves into hearts, galaxies, DNA strands, and more. Open your hand to expand them, close it to pull them back.

No frameworks. No backend. Just a browser, your webcam, and some math.

🌐 **Live Demo:** [particle-motion.vercel.app](https://particle-motion.vercel.app)

---

## 💡 What's actually happening here

Your webcam feed gets processed in real-time by MediaPipe's hand tracking model. It detects 21 landmarks on your hand and measures the distance between your thumb tip and index finger tip. That distance maps directly to an "expansion factor" — which scales the 3D positions of 3,000,000 particles every animation frame.

Each shape (heart, galaxy, DNA, etc.) is a different mathematical formula that computes target XYZ coordinates for every particle. The particles then lerp (smoothly interpolate) toward those targets at 8% per frame, giving that satisfying fluid motion.

Three.js handles all the WebGL rendering with additive blending so particles glow where they overlap.

---

## 🖐️ How to use it

1. Open the site — your browser will ask for camera permission, allow it
2. Hold your hand up in front of the camera
3. **Open hand** → particles expand outward
4. **Pinch (close hand)** → particles contract inward
5. Use the panel on the left to switch shapes and change color

That's it. No setup, no install, nothing to configure.

---

## ✨ Shapes available

| Shape | What it looks like |
|---|---|
| Heart | Classic parametric heart curve |
| Flower | Polar rose with 4 petals |
| Saturn | Sphere with a tilted ring system |
| Firework | Random spherical burst |
| Pyramid | Tapered 3D pyramid volume |
| DNA | Double helix winding along Y-axis |
| Donut | Full torus shape |
| Galaxy | Spiral arms with central density |

---

## 🛠️ Tech stack

| Tool | Role |
|---|---|
| Three.js (r128) | 3D rendering via WebGL |
| MediaPipe Hands | Real-time hand landmark detection |
| Vanilla JavaScript | All logic, no frameworks |
| CSS3 | Glassmorphism UI panel |
| Vercel | Deployment |

---

## 🗂️ Project structure

```
Particle-motion/
├── index.html      # Entry point, loads libraries and UI
├── particle.js     # All the logic — Three.js scene, shape math, hand tracking
├── particle.css    # Glassmorphism control panel styling
```

Three files. That's the whole project.

---

## 🚀 Run it locally

No install needed.

```bash
git clone https://github.com/bhavesh-210/Particle-motion.git
cd Particle-motion
```

Open `index.html` in your browser — or use Live Server in VS Code for best results (camera access works better over localhost than `file://`).

```bash
# If you have live-server
live-server
```

> **Note:** You'll need to allow camera access when the browser prompts. The webcam feed is processed locally — nothing is sent anywhere.

---

## ⚙️ Tweak it yourself

Want to play with the numbers? Everything important is at the top of `particle.js`:

```js
const PARTICLE_COUNT = 3000000;  // More = denser, heavier on GPU
const PARTICLE_SIZE = 0.08;      // Size of each particle dot
```

Want to add a new shape? Add an `else if` block inside `calculateShapeTargets()` with your own XYZ math, then wire up a button in `index.html`. The system handles the rest.

---

## 🌐 Deployed on Vercel

Auto-deploys on every push to `main`.  
👉 [https://particle-motion.vercel.app](https://particle-motion.vercel.app)

---

## 👨‍💻 Built by

**Bhavesh** — [GitHub @bhavesh-210](https://github.com/bhavesh-210)