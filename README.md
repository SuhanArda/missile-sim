# 🚀 Missile Sim

![Next.js](https://img.shields.io/badge/Next-black?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)

A cinematic, interactive guided missile simulation built with modern web technologies. This project visualizes complex tracking algorithms, defensive flares, and dynamic particle-based explosions in a highly responsive HTML5 full-screen canvas.

![Missile Sim Screenshot](./screenshot.png)

## ✨ Features

- **🎯 Advanced Tracking:** Missiles dynamically guide themselves toward the user's cursor.
- **🎇 Cinematic Effects:** Smooth visual feedback including glowing trails, particle explosions, and a retro grid overlay.
- **🛡️ Defensive Flares:** Deploy flares to distract incoming missiles and watch the targeting logic react in real-time.
- **🎛️ Interactive Dashboard:** Adjust simulation parameters (speed, turning rate, etc.) on the fly.
- **📱 Fully Responsive:** The canvas automatically resizes to fit any screen or window size.

---

## 🛠️ Getting Started

Follow these steps to get the simulation running on your local machine.

### Prerequisites

Make sure you have Node.js installed (v18 or newer is recommended).

### Installation

1. Clone the repository and navigate into the project directory:
   ```bash
   git clone https://github.com/SuhanArda/missile-sim.git
   cd missile-sim
   ```

2. Install the required dependencies:
   ```bash
   npm install
   ```

### Running the App

Start the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the simulation in action!

---

## 🎮 Controls

| Action | Control | Description |
| :--- | :--- | :--- |
| **Launch Missile** | `Left Click` | Spawns a new missile targeting your cursor. |
| **Deploy Flare** | `Right Click` | Drops a flare that interrupts missile tracking. |
| **Guide Missiles** | `Mouse Move` | Missiles will dynamically update their paths to chase the cursor. |
| **Reset Simulation** | `RESET_DATA` Button | Clears the canvas of all active missiles, flares, and particles. |

---

## 📂 Project Structure

- `app/page.tsx` — Core simulation logic, UI overlay, and Canvas rendering.
- `app/layout.tsx` — Global Next.js layout wrapper.
- `app/globals.css` — Global styles and custom CSS utilities.

> **Note:** This project relies on custom CSS utilities rather than Tailwind CSS for rendering the simulation UI. All canvas-specific styling is handled directly within `page.tsx`.

---

*Built by [Suhan Arda](https://github.com/SuhanArda)*
