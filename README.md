# Missile Sim

A cinematic guided missile simulation built with Next.js and React. The app visualizes missile paths, target tracking, flares, and particle-based explosions in a full-screen canvas scene.

## Features

- Responsive full-screen canvas simulation
- Launch missiles with left click
- Deploy flares with right click
- Adjustable missile parameters via control panel
- Real-time hit/miss tracking and proximity feedback
- Smooth visual effects: trails, explosions, glow, and grid overlay

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Install

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### Build for production

```bash
npm run build
```

## Controls

- `Left click` → Launch missiles
- `Right click` → Deploy flares
- `Mouse move` → Guide missiles toward cursor
- `RESET_DATA` → Clear current stats and missiles
- `RESET_DEFAULTS` → Restore default simulation values

## Screenshot

To add a screenshot on GitHub, save your image to the repository and reference it here with Markdown:

```md
![Missile Sim Screenshot](./screenshot.png)
```

Then commit `screenshot.png` to the repository.

## Project Structure

- `app/page.tsx` — main simulation UI and canvas logic
- `app/layout.tsx` — global layout and CSS import
- `app/globals.css` — global styles and utility classes

## Notes

This project uses custom CSS utilities instead of Tailwind. Keep the canvas and overlay styles in `app/page.tsx` for the simulation UI.
