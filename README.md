# Flappy Bird 2.0

A simple Flappy Bird-style game built with React and Vite. The game uses an HTML canvas for rendering, supports multiple difficulty levels, and works with both keyboard and mouse controls.

## Features

- Three difficulty modes: `Easy`, `Medium`, and `Hard`
- Canvas-based gameplay with moving pipes and score tracking
- Responsive full-screen layout
- Play with either `Space` or mouse click
- Restart flow after game over

## Tech Stack

- React 19
- Vite
- JavaScript
- CSS
- HTML Canvas API

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run the project

```bash
npm run dev
```

Then open the local Vite URL shown in the terminal, usually:

```text
http://localhost:5173
```

## Available Scripts

- `npm run dev` starts the development server
- `npm run build` creates a production build
- `npm run preview` previews the production build locally
- `npm run lint` runs ESLint

## How to Play

1. Start the app.
2. Choose a difficulty level.
3. Press `Space` or click to start flying.
4. Keep the bird between the pipes.
5. Score points by passing through pipe gaps.
6. If you hit a pipe, the ceiling, or the ground, the game ends.
7. Click or press `Space` on the game over screen to restart and return to level selection.

## Project Structure

```text
Flappy/
|-- public/
|-- src/
|   |-- App.jsx
|   |-- App.css
|   |-- main.jsx
|   `-- index.css
|-- index.html
|-- package.json
`-- vite.config.js
```

## Future Improvements

- Add sound effects and background music
- Add pause and resume support
- Store high scores
- Improve bird and pipe artwork
- Add touch-friendly mobile UI polish

## License

This project is for learning and personal use.
