
# Tetriada

A simple Tetris-inspired browser game built with vanilla JavaScript and the HTML5 Canvas API.

I created this project to practice object-oriented programming, game loops, collision detection, and rendering without using a game engine or frontend framework.

## Features

- Randomly generated falling blocks with predefined shapes.
- Keyboard controls for moving and rotating blocks.
- Collision detection with board boundaries and placed blocks.
- Automatic block placement when a collision occurs.
- Clearing completed rows and updating the score.
- Rendering with the HTML5 Canvas API.

## Tech Stack

- JavaScript (ES6 modules)
- HTML5
- Canvas API
- CSS

No external libraries or frameworks are required.

## Screenshot

![Tetriada gameplay](Tetriada-1.jpg)

## Controls

| Key | Action |
| --- | --- |
| Left Arrow | Move left |
| Right Arrow | Move right |
| Up Arrow | Rotate |
| Down Arrow | Move down |

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Jaroslaw-Baumgart/tetriada.git
cd tetriada
```

Start a local development server, for example using the Live Server extension in VS Code, and open `index.html`.

A local server is required to load the block definitions from `blocks.json`.

## Implementation

The game logic is divided into three main classes:

- `Game` (`script.js`) — initializes the game, handles keyboard input, and runs the update loop.
- `Board` (`Board.js`) — manages the game grid, collision detection, completed rows, and scoring.
- `Block` (`Block.js`) — manages block shapes, movement, rotation, and placement.
- `Renderer` (`Renderer.js`) — handles drawing on the canvas.

Block shapes and their rotation variants are defined in `blocks.json`.

## Project Status

This is an older learning project and is not a complete implementation of Tetris.

The core gameplay is implemented, but some mechanics still need improvement, including rotation collision handling, game-over detection, and row-clearing logic.

The code could also benefit from refactoring and automated tests. No further development is currently planned.
