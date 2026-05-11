# Othello

A browser-based Othello (Reversi) game built as a single HTML file — no dependencies, no build step.

## Features

- **vs Computer** — three difficulty levels:
  - *Easy*: random moves
  - *Medium*: minimax at depth 2, 30% random
  - *Hard*: minimax at depth 5 with alpha-beta pruning and positional weight heuristics
- **2 Player Mode** — local hot-seat play
- **Leaderboard** — top 50 results persisted in `localStorage`, with an in-memory fallback
- **3D disc animations** — drop-in on placement, cascading flip animations on captured pieces
- **Share button** — copies the page URL to clipboard (uses Web Share API on mobile)

## How to Play

Open [index.html](index.html) in any modern browser — no server required.

1. Enter your name (optional).
2. Choose **vs Computer** or **2 Player Mode**.
3. Click a highlighted cell to place your disc.
4. The player who controls the most discs when the board is full wins.

## AI Implementation

The computer plays as White. The minimax algorithm uses:

- **Alpha-beta pruning** to cut off branches early
- A **positional weight matrix** that values corners highly and penalizes cells adjacent to corners
- A **mobility term** that rewards having more available moves than the opponent

## Project Structure

```
othello/
└── index.html   # entire game — HTML, CSS, and JS in one file
```
