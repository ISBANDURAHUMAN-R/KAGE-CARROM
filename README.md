# ◈ KAGE CARROM — 2D Physics-Based Carrom Game

<p align="center">
  <img src="./screenshots/gameplay.png" alt="Kage Carrom - Live Gameplay Board" width="100%">
</p>

<p align="center">
  A browser-based Carrom simulation featuring realistic physics, strategic AI opponents, and official game rules.
</p>

<p align="center">
  <a href="https://isbandurahuman-r.github.io/KAGE-CARROM/">
    <img src="https://img.shields.io/badge/PLAY-LIVE_WEBSITE-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play KAGE CARROM">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Matter.js-0.20-orange" alt="Matter.js">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>


---

## ✴︎ About

KAGE CARROM is a 2D physics-based web simulation of the traditional tabletop Carrom game. It combines realistic rigid-body physics, friction modelling, collision dynamics, and official international rules to recreate the tabletop experience in a browser.

The game features three AI difficulty levels with geometric raycasting and cushion bank-shot calculations. Players can compete locally, challenge AI opponents, or practice their shots in a sandbox mode.

## ❖ Key Features

- **Realistic Physics:** Matter.js-powered 2D physics with collision restitution, friction, and pocket capture dynamics.
- **Official Rules:** Referee system handling turn retention, Queen covering requirements, and penalty deductions.
- **Three AI Opponents:** Rookie, Tactical, and Shadow Master difficulty levels.
- **Bank Shot Calculations:** AI targeting supports direct shots and one-cushion bank shots.
- **Multiple Game Modes:** Local 2-player pass-and-play, single-player versus AI, and practice sandbox.
- **Procedural Audio:** Web Audio API synthesizer generates game sounds without external audio assets.
- **Game Persistence:** LocalStorage saves career statistics, match records, and game settings.
- **Automated Testing:** Unit tests cover referee scoring, turn alternation, and AI targeting heuristics.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Player Input<br/>Pointer / Touch"] --> B["Aim & Impulse Resolver"]
    B --> C["Matter.js Physics Engine"]
    C --> D["Velocity Damping & Collision Handling"]
    D --> E["Pocket Detection"]
    E --> F["Referee Rules Engine"]

    F --> G["Scoring & Turn Management"]
    F --> H["Game State Manager"]

    H --> I["Canvas 2D Renderer"]
    H --> J["LocalStorage Persistence"]
    H --> K["AI Opponent Engine"]

    K --> L["Geometric Raycasting"]
    K --> M["Cushion Bank-Shot Calculation"]
    L --> B
    M --> B

    H --> N["Web Audio API"]
```

## ➵ Quick Start

1. Clone the repository and install its dependencies.
2. Start the Vite development server.
3. Open the local URL displayed in the terminal.
4. Choose a game mode and start playing.

## ⬢ Technologies Used

| Technology | Purpose |
|---|---|
| React 19 | User interface |
| Vite 8 | Development server and build tool |
| Matter.js 0.20 | 2D physics simulation |
| HTML5 Canvas 2D | Game board rendering |
| Tailwind CSS 3.4 | Styling |
| Web Audio API | Procedural sound generation |
| Lucide React | Interface icons |
| Canvas Confetti | Visual effects |
| LocalStorage | Local game data persistence |
| Node.js Test Runner | Automated unit testing |

## ⟡ Requirements

- Node.js v18.0.0 or higher
- npm or yarn
- Modern web browser with Canvas and Web Audio API support

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/KAGE-CARROM.git
cd KAGE-CARROM
```

**2. Install dependencies**

```bash
npm install
```

**3. Start the development server**

```bash
npm run dev
```

**4. Run automated tests**

```bash
npm test
```

**5. Run the linter**

```bash
npm run lint
```

**6. Build for production**

```bash
npm run build
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

KAGE CARROM is an independently developed browser-based Carrom game combining physics simulation, strategic AI, and traditional gameplay rules.
