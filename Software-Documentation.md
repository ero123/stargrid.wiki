# Maze Game
First, run npm install. Then npm start. Done! The site is now running on localhost:3000 (or localhost).

The only files we are editing are in:

* src/
* dist/index.html
* dist/main.css

dist-server/ and parts of dist/ are auto generated during the build step, which is packaged inside of npm start.

# Directory Structure
### main.js
* Starts express server, listens on port
* Creates and starts AsteroidsServerEngine
* * Contains a AsteroidsGameEngine

## Server
AsteroidsServerEngine.js
* Starts collision tracking
* Initializes playerGroups and playerReady
* Adds walls and finish line
* Sends group update when all players have joined

## Client (User)
### ClientEntryPoint.js
* Displays the prompt for username and room code, adds playerOptions
* Creates and starts AsteroidsClientEngine
* * Contains a AsteroidsGameEngine

### AsteroidsRenderer.js
* Contains all code for drawing the shapes in the game.
* Builds canvas.

## Common (shared code)
### AsteroidsGameEngine.js
* Contains all gameplay code
* Contains world generation mechanics

### Asteroid.js, Bullet.js, FinishLine.js, Wall.js, Maze.js, Ship.js
* These are all individual physics objects for each game component.