# Puzzle Game

<div align="center">
  <img src="public/project-logo.svg" alt="Puzzle Game logo" width="120" />
</div>

![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Node](https://img.shields.io/badge/Node-14%2B-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/Status-Playable-22C55E)
![License](https://img.shields.io/badge/License-MIT-green)

<img src="public/github-banner.svg" alt="Puzzle Game banner" width="100%" />

## Hero

A modern, lightweight puzzle game built with Vue 3 for fast play sessions, clean visuals, and a fun challenge loop.

<div align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Play%20Locally-%F0%9F%8E%AF-22C55E?style=for-the-badge" alt="Play locally" /></a>
  <a href="#roadmap"><img src="https://img.shields.io/badge/Roadmap-%E2%9C%93-2563EB?style=for-the-badge" alt="Roadmap" /></a>
</div>

## About / Project showcase

Puzzle Game is a lightweight browser-based challenge app focused on simplicity, responsiveness, and a satisfying gameplay loop. It combines an interactive puzzle selector, multi-level progression, and a clean visual design to create a polished mini-game experience.

## Screenshot gallery

<div align="center">
  <img src="public/puzzle-preview.svg" alt="Puzzle Game main screen" width="720" />
</div>

## Features

- Multiple puzzle difficulty levels
- Responsive Vue interface for desktop and browser play
- Animated gameplay and level selection flow
- Clean, modern UI styling
- Simple setup and fast local development workflow

## Tech stack

| Layer | Stack |
| --- | --- |
| Frontend | Vue 3 |
| Language | JavaScript (ES6+) |
| Build tooling | Vue CLI |
| Runtime | Node.js 14+ |
| Styling | Custom CSS + modern UI design |
| Delivery | Lightweight browser game |

## Feature matrix

| Area | Details |
| --- | --- |
| Gameplay | Sliding puzzle challenge flow with selectable levels |
| UI | Clean browser experience built with Vue 3 components |
| UX | Intuitive controls and modern visual styling |
| Scalability | Easy to extend with more levels, scores, and features |
| Delivery | Lightweight app suitable for demos, portfolio work, and learning |

## Play now / Live demo / Roadmap

### Play now
Run the app locally with:

```bash
npm install
npm run serve
```

### Live demo
This project is designed as a lightweight browser game that can be opened and played immediately after local setup.

### Roadmap
- Add timer and scoring system
- Improve puzzle animations and transitions
- Add sound effects and level unlock logic
- Expand puzzle catalog and game difficulty tuning
- Prepare a more premium release polish for public demo use

## Product-style summary

> Built for quick play, clean presentation, and easy extension. This repo is purposefully lightweight, modern, and easy to showcase in a portfolio or demo environment.

## How it works

```mermaid
flowchart LR
    U[Player] --> UI[Vue App UI]
    UI --> P[Puzzle Selection]
    P --> G[Game Engine]
    G --> R[Score / Records / Progress]
```

## Project structure

- src/App.vue — application shell
- src/components/ — game and UI components
- public/ — static assets and preview artwork
- package.json — frontend scripts and dependencies

## Requirements

- Node.js 14+
- npm

## Quick start

```bash
git clone https://github.com/etienneishimwe01-png/puzzle-game.git
cd puzzle-game
npm install
npm run serve
```

Then open the local Vue app in the browser.

## Production build

```bash
npm run build
```

## Linting

```bash
npm run lint
```

## Notes

This project is intentionally simple, lightweight, and beginner-friendly while still having a polished, professional presentation suitable for public GitHub viewing.

## License

This project is licensed under the MIT License.
