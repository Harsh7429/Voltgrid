<div align="center">

```
██╗   ██╗ ██████╗ ██╗  ████████╗     ██████╗ ██████╗ ██╗██████╗
██║   ██║██╔═══██╗██║  ╚══██╔══╝    ██╔════╝ ██╔══██╗██║██╔══██╗
██║   ██║██║   ██║██║     ██║       ██║  ███╗██████╔╝██║██║  ██║
╚██╗ ██╔╝██║   ██║██║     ██║       ██║   ██║██╔══██╗██║██║  ██║
 ╚████╔╝ ╚██████╔╝███████╗██║       ╚██████╔╝██║  ██║██║██████╔╝
  ╚═══╝   ╚═════╝ ╚══════╝╚═╝        ╚═════╝ ╚═╝  ╚═╝╚═╝╚═════╝
```

### ⚡ Connect · Survive · Dominate ⚡

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Canvas API](https://img.shields.io/badge/Canvas_API-00D4FF?style=for-the-badge&logo=html5&logoColor=white)](#)
[![No Dependencies](https://img.shields.io/badge/Zero_Dependencies-00C851?style=for-the-badge)](#)
[![Play Now](https://img.shields.io/badge/▶_Play_Now-FF6B35?style=for-the-badge)](https://voltgrid.netlify.app/)

**A browser-based puzzle-defense game built with pure Vanilla JS + Canvas API**

[🎮 Play Live](https://voltgrid.netlify.app/) · [📖 How to Play](#-how-to-play) · [🏗️ Architecture](#️-technical-architecture) · [🚀 Deploy](#-deployment)

</div>

---

## 🎮 What is VOLT GRID?

**VOLT GRID** is an original HTML5 puzzle-defense game where players rotate circuit tiles on a dynamic grid to route electricity from a **power source** to destination nodes — while defending the circuit against timed waves of **viruses** trying to corrupt the grid.

It blends the satisfying tile-rotation mechanics of classic pipe-puzzle games with real-time wave-defense pressure — easy to learn, increasingly demanding to master.

> *"Route electricity through a corrupted grid. Every tile rotation matters. Every second counts. Don't let the viruses win."*

---

## ✨ Core Gameplay Loop

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   ⚡ POWER SOURCE  ──►  🔄 ROTATE TILES  ──►  🏙 NODE   │
│                                ▲                        │
│                                │                        │
│         🛡 DEFEND ◄──  🦠 VIRUS WAVES                   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

| Pillar | Description |
|--------|-------------|
| **⚡ CONNECT** | Rotate tiles to build unbroken wire paths from the source to all destination nodes |
| **🛡 SURVIVE** | Defend against virus waves that corrupt tiles — tap 3× to repair each corrupted tile |
| **🏆 DOMINATE** | Score by keeping multiple circuits active, killing viruses, and completing objectives |

---

## 🕹️ How to Play

### Controls
| Action | Desktop | Mobile |
|--------|---------|--------|
| Rotate tile | `Left Click` | `Tap` |
| Activate Overcharge blast | `Click target tile` | `Tap target tile` |
| Cancel Overcharge | `Right Click` | `Long Press canvas` |
| Mute audio | `M` key | Mute button |

### Win Condition
Fill the **Power Meter to 100%** by keeping circuit paths connected. More simultaneous active paths → faster fill rate:

```
1 path active  →  1.0× fill rate
2 paths active →  1.8× fill rate
3 paths active →  2.2× fill rate
```

### Game Over
When **85%+ of path tiles** are simultaneously corrupted by viruses — the grid fails.

---

## ⚔️ Virus Types

| Virus | Colour | Unlocks | Behaviour |
|-------|--------|---------|-----------|
| **Crawler** | 🔴 Red | Level 1 | Standard — moves toward uncorrupted tiles. 1 HP |
| **Splitter** | 🟠 Orange | Level 7 | Spawns a Crawler 2.5s after being killed. 1 HP |
| **Surge** | 🟣 Purple | Level 13 | Tough — requires 2 Overcharge hits to destroy. 2 HP |

---

## 🗺️ Level Structure

**20 Campaign Levels** across 4 districts + **Endless Mode**

| District | Name | Levels | Grid | Max Viruses | Difficulty |
|----------|------|--------|------|-------------|------------|
| 01 | **The Suburbs** | 1–5 | 8×8 | 2 | 🟢 Easy |
| 02 | **Industrial Zone** | 6–10 | 8×8 | 4 | 🟡 Medium |
| 03 | **Downtown Core** | 11–15 | 10×10 | 6 | 🔴 Hard |
| 04 | **Data Center** | 16–20 | 10×10 | 8 | 💀 Expert |

---

## ⚡ Overcharge Ability

Build the **Overcharge meter** by connecting circuit paths. When full, blast a 5×5 area:
- ✅ Instantly kills **all viruses** in range
- ✅ Instantly repairs **all corrupted tiles** in range
- ✅ Triggers a **particle explosion** effect

---

## 🏗️ Technical Architecture

```
VOLT GRID
│
├── index.html          ← Entire game (single file, ~1,342 lines)
│   │
│   ├── <style>         ← CSS — full UI, responsive layout, animations
│   │    ├── Menu, Level Select, HUD
│   │    ├── Desktop sidebar + Canvas layout
│   │    └── Mobile portrait/landscape adaptive layout
│   │
│   └── <script>        ← Vanilla JS (~260 functions/constants)
│        ├── Game State Management
│        ├── Canvas 2D Rendering Engine
│        ├── Tile System (12 tile types, rotation logic)
│        ├── Power & Circuit Pathfinding (BFS/flood fill)
│        ├── Wave Defense & Virus AI
│        ├── Overcharge System
│        ├── Scoring & Combo Multiplier
│        ├── 20-Level Config + Endless Mode
│        ├── localStorage High Score Persistence
│        └── CrazyGames SDK v3 Integration
```

### Key Technical Highlights
- **Zero build tools** — pure HTML5, no npm, no bundler, no framework
- **Canvas 2D API** for all game rendering with custom tile drawing
- **BFS pathfinding** for circuit connectivity detection
- **Responsive layout** — desktop sidebar + mobile portrait/landscape adaptive via CSS + JS
- **Web Audio API** for procedurally generated sound effects
- **localStorage** for persistent high score leaderboard

---

## 🚀 Deployment

### Option 1 — GitHub Pages (Recommended, Free)

```bash
# 1. Clone this repo
git clone https://github.com/YOUR_USERNAME/voltgrid.git
cd voltgrid

# 2. The game is ready — just push!
git add .
git commit -m "🎮 Initial release: VOLT GRID v1.0"
git push origin main

# 3. Enable GitHub Pages:
#    Settings → Pages → Source: Deploy from branch → main → / (root)
```

Your game will be live at: `https://YOUR_USERNAME.github.io/voltgrid/`

---

### Option 2 — Netlify (Drag & Drop, 30 seconds)

1. Go to [netlify.com](https://netlify.com) → **Add new site → Deploy manually**
2. Drag the `index.html` file onto the deploy area
3. Done — live at **https://voltgrid.netlify.app/** ✅

---

### Option 3 — Vercel

```bash
npm i -g vercel
vercel --name voltgrid
# Follow prompts → deployed in seconds
```

---

## 📁 Repository Structure

```
voltgrid/
├── index.html          ← The entire game (push this!)
└── README.md           ← This file
```

> **Why a single file?** VOLT GRID is architected as a standalone HTML5 game intentionally — zero dependencies, zero build steps, instantly deployable anywhere. Drop `index.html` on any static host and it runs.

---

## 🎯 Scoring System

| Event | Points | Multiplier |
|-------|--------|------------|
| Circuit path connected | 150 × active paths | Combo (×1.0–×5.0) |
| Virus killed (Overcharge) | 80 per kill | Combo |
| Wave survived | 200 per wave | Flat bonus |
| Objective: All circuits connected | +500 | One-time |
| Objective: Survive N waves | +300 | One-time |
| Objective: Kill N viruses | +400 | One-time |

*Combo multiplier grows by +0.1× every 3 consecutive successful circuit connections, capped at ×5.0*

---

## 🛠️ Built With

- **HTML5 Canvas API** — game rendering
- **Vanilla JavaScript (ES6+)** — all game logic
- **CSS3** — UI, responsive design, animations
- **Web Audio API** — procedural sound effects
- **localStorage API** — high score persistence
- **CrazyGames SDK v3** — monetization integration

---

## 👨‍💻 Developer

Built by **Harsh** — MCA Final Year · Full Stack Developer

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](#)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)

---

<div align="center">

**⚡ VOLT GRID — Route electricity. Defend the grid. Dominate. ⚡**

*Made with Vanilla JS + Canvas API · No frameworks · No dependencies*

</div>
