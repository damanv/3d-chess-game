# 3D Chess Game

Play 3D chess against the computer in your browser. The whole game is one HTML file, built with Claude using Three.js and chess.js.

### [▶ Play the live demo](https://dvtechedu.com/projects/3d-chess-game-97euua)

[![3D chess board floating in the Cosmic Nebula background](images/cosmic-nebula.jpg)](https://dvtechedu.com/projects/3d-chess-game-97euua)

## Features

- **Full chess rules:** check, checkmate, stalemate, castling, en passant, promotion and draws
- **Computer opponent:** Beginner, Casual, Club player or Strong, playing as White or Black
- **Staunton-style pieces:** polished ivory and dark walnut on a wooden board
- **Animated moves:** pieces lift, glide and land, and captured pieces are knocked over and fade out
- **Sounds and check glow:** move and capture sounds, with a red glow under a king in check
- **Five animated backgrounds:** all made in code, with no image files
- **Recording mode:** a clean vertical 9:16 view with four camera shots, for making Shorts and Reels
- **Extras:** undo, hints, move list, saved games and Copy PGN

## Backgrounds

| Neon City | Royal Hall |
|---|---|
| ![Neon City background](images/neon-city.jpg) | ![Royal Hall background](images/royal-hall.jpg) |
| **Volcano** | **Zen Sunset** |
| ![Volcano background](images/volcano.jpg) | ![Zen Sunset background](images/zen-sunset.jpg) |

## Run it on your computer

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Double-click `index.html` to open it in your browser.

There is nothing to install or build. Three.js and chess.js are inside the file, so the game also works offline. Only the web fonts need the internet.

## Controls

| Action | How |
|---|---|
| Move a piece | Click it, then click a highlighted square, or drag it there |
| Turn the board | Drag anywhere off your own pieces |
| Zoom | Scroll or pinch |
| Next background | `B` |
| Recording mode on or off | `R` |

In recording mode:

| Key | Camera shot |
|---|---|
| `1` | Slow orbit |
| `2` | Low swoop past the pieces |
| `3` | Top view |
| `4` | Close-up that follows the last move |

Recording mode sets up the shot but does not save a video, so use your own screen recorder.

## Build it yourself with Claude

This game was made with 6 prompts. Get them from the [project page on dvtechedu.com](https://dvtechedu.com/projects/3d-chess-game-97euua): click **Download prompts**, then paste them into Claude one at a time, in order, in the same chat. Claude writes new code each time, so your game will look a little different.

## Credits

- Made by [DV Tech Education](https://dvtechedu.com)
- [Three.js](https://threejs.org) for 3D graphics (MIT License)
- [chess.js](https://github.com/jhlywa/chess.js) for the chess rules (BSD 2-Clause License)

The full library licenses are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
