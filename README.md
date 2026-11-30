## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/kage-carrom/actions/workflows/deploy.yml"><img src="https://github.com/ISBANDURAHUMAN-R/kage-carrom/actions/workflows/deploy.yml/badge.svg" alt="Deploy"></a>   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">   <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8">   <img src="https://img.shields.io/badge/Matter.js-0.20-4B5563" alt="Matter.js 0.20">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
kage-carrom/
├── .github/
│   └── workflows/
├── dist/
│   ├── assets/
│   └── index.html
├── screenshots/
│   ├── gameplay.png
│   └── menu.png
├── src/
│   ├── components/
│   ├── game/
│   ├── utils/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── tests/
│   ├── ai.test.js
│   └── rules.test.js
├── .gitignore
├── .oxlintrc.json
├── index.html
├── LICENSE
├── package.json
├── package-lock.json
├── postcss.config.js
├── README.md
├── tailwind.config.js
└── vite.config.js
```
```

❖ Key Features

- 2D top-down physics engine powered by Matter.js with realistic rebound restitution and pocket suction dynamics.
- Complete official Carrom referee system enforcing turn retention, Queen covering requirements, and penalty deductions.
- Three AI difficulty tiers (Rookie, Tactical, and Shadow Master) supporting direct and 1-cushion bank shots.
- Procedural audio synthesizer built with the Web Audio API with zero external audio asset dependencies.
- Local 2-player pass-and-play, single-player vs AI, and practice sandbox game modes.
- LocalStorage persistence for career statistics, match records, and game settings.
- Automated unit test suite covering referee scoring, turn alternation, and AI targeting heuristics.

➵ Quick Start

1. Ensure Node.js `v18.0.0` or higher and npm are installed.
2. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/kage-carrom.git
   cd kage-carrom
   npm install
   ```

⬢ Technologies Used

- **Frontend Framework:** React 19, Vite 8
- **Physics & Rendering:** Matter.js 0.20, HTML5 Canvas 2D
- **Styling & Icons:** Tailwind CSS 3.4, Lucide React, Canvas Confetti
- **Audio:** Web Audio API (procedural synthesis)
- **Testing & Linting:** Node.js Test Runner (`node:test`), Oxlint

➴ System Architecture

```mermaid
flowchart TD
    A["Pointer /<br/>Touch\nInput"] --> B["Aim &\nImpulse<br/>Resolver"]
    B --> C["Matter.js<br/>2D\nPhysics"]
    C --> D["Velocity Damping\n&<br/>Pocket Capture"]
    D --> E["Referee\nRules<br/>Engine"]
    E --> F["Canvas\n2D<br/>Renderer"]
    E --> G["Procedural<br/>Web\nAudio"]
```

```mermaid
flowchart TD
    Mode["Select Game\nMode<br/>AI / Local /\nSandbox"] --> Aim["Position\nStriker<br/>& Set\nShot Power"]
    Aim --> Sim["Step\nMatter.js<br/>Rigid-Bo\ndy Physics"]
    Sim --> Judge["Evaluate\nPockets,<br/>Queen &\nFouls"]
    Judge --> Turn{"Turn Retained<br/>or Match End?"}
    Turn -- Switch --> Next["Switch Turn\nor<br/>Trigger AI\nShot"]
    Next --> Aim
    Turn -- Retain --> Aim
    Turn -- Game Over --> Win["Show Match\nResult<br/>& Save\nStats"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

1. Ensure Node.js `v18.0.0` or higher and npm are installed.
2. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/kage-carrom.git
   cd kage-carrom
   npm install
   ```

※ Developer

**Isbandu Rahuman R.**

## About The Project

Kage Carrom is a 2D physics-based web simulation of the traditional tabletop Carrom board game. It features accurate zero-gravity rigid-body dynamics, powder friction modeling, and official international rules enforcement including Queen cover mechanics and penalty scratches. The project also provides three distinct AI opponents utilizing geometric raycasting and cushion bank shot calculations.

**Live Website:** [https://isbandurahuman-r.github.io/KAGE-CARROM/](https://isbandurahuman-r.github.io/KAGE-CARROM/)

## System Architecture

```mermaid
flowchart TD
    A["Pointer /<br/>Touch Input"] --> B["Aim & Impulse<br/>Resolver"]
    B --> C["Matter.js<br/>2D Physics"]
    C --> D["Velocity Damping &<br/>Pocket Capture"]
    D --> E["Referee Rules<br/>Engine"]
    E --> F["Canvas 2D<br/>Renderer"]
    E --> G["Procedural<br/>Web Audio"]
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Mode["Select Game Mode<br/>AI / Local / Sandbox"] --> Aim["Position Striker<br/>& Set Shot Power"]
    Aim --> Sim["Step Matter.js<br/>Rigid-Body Physics"]
    Sim --> Judge["Evaluate Pockets,<br/>Queen & Fouls"]
    Judge --> Turn{"Turn Retained<br/>or Match End?"}
    Turn -- Switch --> Next["Switch Turn or<br/>Trigger AI Shot"]
    Next --> Aim
    Turn -- Retain --> Aim
    Turn -- Game Over --> Win["Show Match Result<br/>& Save Stats"]
```

## Usage

```bash

## Start Development Server

npm run dev

## Run Linter

npm run lint

## Build For Production

npm run build

## Preview Production Build

npm run preview
```

Open the local Vite URL (typically `http://localhost:5173`) in your browser to play.

## Testing

Run the automated unit test suite (`tests/ai.test.js` and `tests/rules.test.js`) using the built-in Node.js test runner:

```bash
npm test
```

## Future Improvements

- Add online multiplayer matchmaking over WebSockets/WebRTC.
- Add shot replay playback and match telemetry graphs.
- Expand AI multi-cushion bank shot planning and trick-shot presets.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, ensure `npm test` and `npm run lint` pass, and open a pull request.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [https://github.com/ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)  
Live Website: [https://isbandurahuman-r.github.io/KAGE-CARROM/](https://isbandurahuman-r.github.io/KAGE-CARROM/)

