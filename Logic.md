This article contains development results for game logic.

**Logic demonstrations on YouTube**
- [First game start logic with menu interaction](http://www.youtube.com/watch?v=ZzGPdUKbQHE)

## HTML default file with blank screen

Display HTML: [default.html](https://github.com/MKelm/mct/blob/master/lib/display/default.html)
- jquery.js (external, header) [for document.ready, hotkeys, json files with predefined game data]
- pixi.js (external, header) [for webgl/canvas 2D graphics renderer]
- init.js (base, header, includes init logic start)
- animate.js (display, header)
- menu.js (display, header)
- logo.js (display, header)
- init.js (display, body, includes further init logic start)

## Initialization

Base JS: [init.js](https://github.com/MKelm/mct/blob/master/lib/base/init.js)
- initialize base values object
- initialize database / storage and important base values

Display JS: [animate.js](https://github.com/MKelm/mct/blob/master/lib/display/animate.js)
- set empty base value array for animate settings (define setting objects with objects to animate)
- includes animate function (loop function) with support for animate settings in base values

Display JS: [init.js](https://github.com/MKelm/mct/blob/master/lib/display/init.js)
- set important base values for display / pixi and assetsToLoad array
- wait on document ready and timeout with a minimal time value (for correct full screensize)
- Set up pixi.js and transparent auto-detection renderer
- Get current display size ratio by using 1280x1024 as default size (all assets are designed for this size)
- Starting frame animation in renderer by calling animate function from animate.js (display)
- Load all assets by using assetsToLoad 
- Finally call add logo function from Start / logo.js (display) 

## Start
Display JS: [logo.js](https://github.com/MKelm/mct/blob/master/lib/display/logo.js) (add function)
- Add logo and rotating background with rotation animation
- call add menu method from menu.js (display)

Display JS: [menu.js](https://github.com/MKelm/mct/blob/master/lib/display/menu.js) (add function)
- Add menu title text
- Add interaction button: Start game -> dummy alert message (currently, needs start game function)
- Add interaction button: End game -> call close all windows function in node-webkit gui app

## Game
Not implemented yet.

Base JS: game.js (start function)
- initialize random companies for technology markets
- initialize random products for technology level 1
- call show function from planet.js (display)

Display JS: planet.js (show function)
- set planet element(s) and on screen windows for statistics
- set element(s)/actions for interaction