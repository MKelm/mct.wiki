This article contains an overview about the general game logic. But there is no warranty that this article is up to date and complete. You should use it as an introduction into the game logic only, and look into the source code / documentation after that. The game logic is in an early stage ...

**Logic demonstrations on YouTube**
- [First game start logic with menu interaction](http://www.youtube.com/watch?v=ZzGPdUKbQHE)

## Launcher scripts

The game starts with a launcher script from the [root folder](https://github.com/mctteam/mct). The file depends on the system you use.

For developers: The Google closures compiler has it own compiler launcher scripts, called compile.sh and compile-run.sh but you have to modify the absolute library path in the run script, to make it workable.
Or you have to open [lib/display/mct.html](https://github.com/mctteam/mct/blob/master/lib/display/mct.html) manually, which uses the compiled game logic file ...

## Game start

... otherwise the game starts with [lib/display/default.html](https://github.com/mctteam/mct/blob/master/lib/display/default.html) which will load additional javascript logic files.

### Loading library files

The game library contains three types of library files:
- [external libraries](https://github.com/mctteam/mct/tree/master/lib/external)
- [files related to game contents (base)](https://github.com/mctteam/mct/tree/master/lib/base)
- [files related to display contents (display)](https://github.com/mctteam/mct/tree/master/lib/display)

The [lib/display/mct.js](https://github.com/mctteam/mct/blob/master/lib/display/mct.js) is an exception, because it is a compilation of all MCT logic files for the compiled version.

## Initialization

The game has too initialization files calles *init.js* for game and display related contents.

## Display contents

Display contents are:
- [display scenes](https://github.com/mctteam/mct/tree/master/lib/display/scenes)
- [display windows](https://github.com/mctteam/mct/blob/master/lib/display/window.js)
- [display texts](https://github.com/mctteam/mct/tree/master/lib/display/txt)
- [display objects](https://github.com/mctteam/mct/tree/master/lib/display/objects)
- [display assets](https://github.com/mctteam/mct/tree/master/lib/display/gfx-packed)

Game contents are:
- [events](https://github.com/mctteam/mct/blob/master/lib/base/eventManager.js)
- [game data](https://github.com/mctteam/mct/tree/master/lib/base/data)
- [game logic](https://github.com/mctteam/mct/blob/master/lib/base/game.js)

The [audio manager](https://github.com/mctteam/mct/blob/master/lib/base/audio.js) is located in the game contents too, currently. But maybe it will combined in an seperate audio folder with the sub folders for music and effects from the [sound folder](https://github.com/mctteam/mct/tree/master/lib/sound).