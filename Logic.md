This article contains development results for game logic.

Display HTML: default.html 
- pixi.js (external, header) 
- init.js (base, header)
- more js files for further implementations
- init.js (display, body, includes logic start)
- logo.js (display, body, further display logic)
- animate.js (display, body, further display logic)

## Initialization
Display JS: init.js
- Set up pixi.js and window content for full screen
- Call init function from init.js (base)
- continue with Start / logo.js (display)

Base JS: init.js
- initialize database / storage
- initialize default values / variables

## Start
Display JS: logo.js
- Add logo, title elements with textures
- continue with animate.js (display)

Display JS: animate.js
- Add logo, title elements with textures
- Wait some seconds
- call menu function from menu.js (display)

Display JS: menu.js
- Change to menu screen / elements
- Interaction: Start game -> call start function from game.js (base)
- More interactions
- Interaction: End game -> call close function from node-webkit

## Game

Base JS: game.js (start function)
- initialize random companies for technology markets
- initialize random products for technology level 1
- call show function from planet.js (display)

Display JS: planet.js (show function)
- set planet element(s) and on screen windows for statistics
- set element(s)/actions for interaction