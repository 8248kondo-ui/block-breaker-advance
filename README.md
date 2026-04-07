# 🧱 Block Breaker Advance

A classic brick-breaking game built with **HTML5 Canvas** and **vanilla JavaScript**.  
No frameworks, no dependencies — runs directly in any modern browser!

## 🎮 Play

Just open `block.html` in your browser and start playing!

```
Double-click block.html → opens in browser → Click to start
```

## ✨ Features

- **3 Stages** with unique brick layouts
  - Stage 1: Simple formation — perfect for warm-up
  - Stage 2: Scattered pattern with tougher bricks
  - Stage 3: Checkerboard pattern with ultra-hard bricks
- **3 Brick Durability Levels**
  - 🟠 Orange — 1 hit
  - 🔵 Blue — 2 hits
  - 🟣 Purple — 3 hits
- **3 Lives system** — lose a life when the ball drops, game over at 0
- **Ranking system (Top 3)** — scores are saved to `localStorage` using `JSON.stringify` / `JSON.parse`
- **Progressive difficulty** — ball speeds up with each stage
- **Particle effects** on brick destruction
- **Paddle angle control** — hit position on the paddle changes rebound angle
- **Collision physics** — accurate overlap-based detection prevents ball clipping

## 🕹️ Controls

| Action | Input |
|--------|-------|
| Move paddle | Mouse movement |
| Start / Restart | Click on canvas |

## 📁 File Structure

```
block-breaker-advance/
└── block.html   # All game logic, rendering, and UI in a single file
```

## 🛠️ Technical Highlights

- **Game state machine**: `MENU` → `PLAYING` → `GAMEOVER` / `CLEAR`
- **Collision detection**: Circle-rectangle closest-point algorithm with overlap correction
- **Ranking persistence**: `localStorage` stores top 3 scores as a JSON array, sorted in descending order
- **Stage design**: Each stage layout is defined as a 2D array — easy to extend with new stages

## 🚀 How to Add a New Stage

Add a new 2D array to `STAGE_DESIGNS` in `block.html`:

```js
// 0 = empty, 1 = orange (1hp), 2 = blue (2hp), 3 = purple (3hp)
[
    [3, 3, 3, 3, 3, 3, 3, 3],
    [0, 2, 0, 2, 2, 0, 2, 0],
    [1, 0, 1, 0, 0, 1, 0, 1]
]
```

## 📜 License

MIT License — feel free to use, modify, and share!
