# Space Explorer

A 2D browser-based space shooter created as a web development course project. The player controls a spaceship, collects resources, and fights enemy ships while trying to survive and earn points.

## Features

- Keyboard-controlled movement and shooting
- Randomly spawning enemies and collectible resources
- Enemy projectiles and collision detection using Phaser Arcade Physics
- Real-time score and lives display
- Camera shake and flash effects
- Game-over screen with click-to-restart functionality

## Technologies

HTML5, CSS3, JavaScript (ES6 classes), and Phaser 3.60.0.

## How to run

Open `index.html` in a modern desktop browser with an internet connection. No local installation or build step is required. Alternatively, serve the folder using a local HTTP server and open the page in your browser.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move the spaceship |
| Space | Fire a projectile |
| Mouse click after game over | Restart |

The game starts with three lives. Collect resources for 10 or 20 points and hit enemies for 50 points.

## Project structure

- `index.html`: HTML layout, CSS styling and JavaScript game logic.
- `README.md`: Project documentation.

## Dependencies and limitations

Phaser is loaded from jsDelivr; sprites and backgrounds are loaded from the Phaser Labs example asset server. An internet connection and continued availability of these resources are required. The original game uses a fixed 800 × 600 canvas and keyboard controls. It is a coursework prototype, not a production-ready game. Browser runtime behavior has not been independently verified for this packaged version.

## Credits

Academic web development project. Game framework: [Phaser](https://phaser.io/). External example graphics are referenced from [Phaser Labs](https://labs.phaser.io/); they are not original artwork or included as local files. Their respective rights remain with their owners.
