# GRASP — A Hand Study (Dexterous Hand × Renaissance)

### ▶ Live: **https://grasp-hand-study.vercel.app**

A cinematic scrollytelling concept page that places a tendon‑driven robotic hand inside the world
of the Renaissance workshops — the hero flies through frescoes and plaster on scroll and opens into
an anatomy‑style teardown.

An unofficial concept study / portfolio piece. Built with the
[`hardware-art-crossover`](https://github.com/Aurora-zyy/hardware-art-crossover) skill.

## What's under the hood

- **Hero model** — a procedural three.js tendon‑driven hand (`tools/renderer2.html`), rendered to
  turntable + spread image sequences (`assets/seq2/`) and played on a canvas by scroll‑driven yaw.
  Architecture follows Tesla's published Optimus V3 patent figures (4 DoF/finger + 2 wrist, 3
  tendons/finger from forearm actuators, wrist cable re‑stack; patent numerals 150A / 174 / 152 / 12
  reused as teardown annotations); industrial finish informed by the Unitree dexterous hand.
- **Grammar** — huge hero word → thesis → the quiet frame → anatomy teardown → editorial card outro;
  two‑voice type (Archivo × Cormorant), a thin blueprint line layer, public‑domain fresco art.

## Run locally

```bash
python3 -m http.server 8123     # serve over HTTP — file:// blocks WebGL textures
# → http://localhost:8123
```

Verification / export modes: `?f=1..5` freezes a beat (still‑frame), `?p=<0..1>` scrubs the scroll.

## Credits

Renaissance artworks public domain via Wikimedia Commons. Hardware architecture references Tesla's
Optimus V3 patent figures + the Unitree dexterous hand. Not affiliated with any manufacturer — an
unofficial concept study.
