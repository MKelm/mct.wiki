This article contains development results for game logic. But there is no warranty that this article is up to date and complete. You should use it as an introduction into the game logic only, and look into the source code / documentation after that.

**Logic demonstrations on YouTube**
- [First game start logic with menu interaction](http://www.youtube.com/watch?v=ZzGPdUKbQHE)

## HTML default file with blank screen

Display HTML: [default.html](https://github.com/MKelm/mct/blob/master/lib/display/default.html)
- jquery.js (external, header) [for document.ready, hotkeys, json files with predefined game data]
- pixi.js (external, header) [for webgl/canvas 2D graphics renderer]
- init.js (base, header, includes init logic start)
- animate.js (display, header)
- sceneMenu.js (display, header)
- scenePlanet.js (display, header)
- init.js (display, body, includes further init logic start)

## Initialization

Base JS: [init.js](https://github.com/MKelm/mct/blob/master/lib/base/init.js)
- initialize base values object
- initialize database / storage and important base values

Display JS: [animate.js](https://github.com/MKelm/mct/blob/master/lib/display/animate.js)
- set empty base value array for animate settings (define setting objects with objects to animate)
- includes animate function (loop function) with support for animate settings in base values
- includes toggle function for current scene visibility

Display JS: [init.js](https://github.com/MKelm/mct/blob/master/lib/display/init.js)
- set important base values for display / pixi and assetsToLoad array
- wait on document ready and timeout with a minimal time value (for correct full screensize)
- Set up pixi.js and transparent auto-detection renderer
- Get current display size ratio by using 1280x1024 as default size (all assets are designed for this size)
- Starting frame animation in renderer by calling animate function from animate.js (display)
- Load all assets by using assetsToLoad 
- Finally call add function from Menu / sceneMenu.js (display) 

## Menu
Display JS: [sceneMenu.js](https://github.com/MKelm/mct/blob/master/lib/display/sceneMenu.js) (add function)
- Add game logo and rotating background with rotation animation
- Add menu title text
- Add interaction button: Start game -> call add function from Game / scenePlanet.js (display)
- Add interaction button: End game -> call close all windows function in node-webkit gui app
- includes toggle function for menu scene visibility

## Game
Display JS: [scenePlanet.js](https://github.com/MKelm/mct/blob/master/lib/display/scenePlanet.js) (show function)
- call initialize function from game.js (base)
- set planet element(s) and on screen windows for statistics (todo)
- set element(s)/actions for interaction (todo)
- includes toggle function for planet scene visibility

Base JS: game.js (initialize function) (todo)
- initialize random companies for technology markets
- initialize random products for technology level 1
- call show function from planet.js (display)