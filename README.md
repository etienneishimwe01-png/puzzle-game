# Puzzle Game

![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Playable-22C55E)
![License](https://img.shields.io/badge/License-MIT-green)

A polished sliding-puzzle game built with Vue 3 for quick, responsive gameplay. The project includes multiple puzzle levels, a challenge selection flow, and a clean game interface designed for a modern desktop/browser presentation.

## Preview

![Puzzle Game preview](public/puzzle-preview.svg)

## Features

- Multiple puzzle difficulty levels
- Responsive Vue interface for desktop and browser play
- Animated gameplay and level selection flow
- Clean, modern UI styling
- Simple setup and fast local development workflow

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
