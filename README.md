# IM Rubiks — 3D Portfolio

React + Vite portfolio for **IM Rubiks**, set up for Three.js / React Three Fiber (`@react-three/fiber`, `@react-three/drei`, `three`, Framer Motion).

## Run

```bash
npm install
npm run dev
```

Build: `npm run build` · Preview: `npm run preview`

## Algorithm — intended 3D portfolio loop

```
main.jsx
  → App root
  → Canvas (R3F) hosts the 3D scene (cube / brand / camera)
  → Framer Motion overlays UI (nav, sections, CTAs)
  → Scroll or interaction updates scene uniforms / camera
  → Static Vite build → deploy
```

1. Boot Vite + React.
2. Mount a WebGL canvas via React Three Fiber; Drei helpers for controls/lights/assets.
3. UI chrome layers with Framer Motion; state bridges scroll ↔ scene.
4. Production build is a static SPA.

> Related: `im-rubiks-react`, `im-rubiks-website`. `src/App.jsx` may still be the Vite starter until the full scene is wired.

## Stack

- React 19, Vite
- Three.js, R3F, Drei
- Framer Motion, Tailwind (PostCSS)
