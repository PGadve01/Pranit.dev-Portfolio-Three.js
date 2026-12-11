# DevDesk 3D — Interactive Developer Portfolio

An interactive 3D developer desk portfolio built with **Three.js**, **React 19**, **TypeScript**, and **Tailwind CSS**, blending retro golden-amber warmth, neon accents, and a procedural Web Audio lo-fi turntable.

## Features

- **Interactive 3D Workspace**: Orbit freely or click directly on desk stations (**Dual Monitors**, **Pegboard & Shelf**, **Vinyl & Lava Corner**, **Neon Heart Wall**, and **Desk Setup**) with smooth damped camera transitions.
- **Retro Amber & Retro Neon Modes + Brightness Slider**: Toggle between **Retro Amber** and **Retro Neon** lighting and dial in room & neon brightness from `0%` to `100%` using the mobile-style brightness slider.
- **5 Built-In Procedural Lo-Fi Songs**: Switch between 5 Web Audio lo-fi tracks (*Midnight Desk*, *Rain on Glass*, *Neon Shibuya 2AM*, *Terracotta Groove*, and *Golden Sunrise*) with zero external audio files required.
- **Dual Monitor Modes**: Toggle the 3D monitors between **Screen OS** (interactive workspace overlay) and **Wave Art** (retro groovy wallpaper).
- **Zero-Dependency Procedural Assets**: All textures, surface maps, and lo-fi audio synths are generated procedurally in code.

---

## Running in VS Code Terminal

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [VS Code](https://code.visualstudio.com/)

### Step-by-Step Commands

1. **Open the project folder in VS Code** and open the integrated terminal (`Ctrl + ~` on Windows/Linux or `Cmd + ~` on macOS).

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the local development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

4. **Optional verification & production build commands:**
   ```bash
   # Type-check TypeScript
   npm run lint

   # Build for production (outputs to dist/)
   npm run build

   # Preview the production build locally
   npm run preview
   ```

---

## Customizing Your Portfolio & Social Links

Open `src/data/portfolioData.ts` in VS Code to customize:
- **`DEVELOPER_PROFILE`**: Your name, role, location, bio, and email.
- **`SOCIAL_MEDIA_LINKS`**: Look for `// NOTE: PUT YOUR SOCIAL MEDIA URLS HERE!` and replace the placeholder URLs and handles with your real GitHub, LinkedIn, X/Twitter, Instagram, and YouTube links.
- **`PROJECTS`, `EXPERIENCE`, and `TECH_STACK`**: Update with your own work and skills.

---

## Pushing to GitHub from VS Code Terminal

```bash
git init
git add .
git commit -m "Initial commit: DevDesk 3D portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

---

## Tech Stack

- **3D Rendering**: Three.js (`WebGLRenderer`, `ACESFilmicToneMapping`, `RoomEnvironment`, `UnrealBloomPass`, `OrbitControls`)
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React
- **Audio**: Web Audio API procedural lo-fi synthesizer

