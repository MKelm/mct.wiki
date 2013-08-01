This article contains information about details how to change different parts of the game to add own modifications in the game.

Look into the [logic article](https://github.com/MKelm/mct/wiki/Logic) to get an overview about the the game logic.

## What you should use

Here is a concept of what you should use to change / add things in Mass Control Tycoon:
- JavaScript logic for all logic related contents
- JSON files for all types of definition files and data resources
- HTML/CSS files if you want to add special DOM layers offering additional interfaces in front of the graphics renderer
- Text files for documentation / descriptions
- Shell scripts if you want to add automatic processes
- Useful tools binary or html/css/javascript files
- [using node.js modules](https://github.com/rogerwang/node-webkit/wiki/Using-Node-modules) by the internal node-webkit api or by external modules
  - more about [creating own node.js modules (C++ bindings)](https://github.com/mctteam/mct/issues/38)

Notes for using timers: 
- use [mct.setTimeout(function, delay)](https://github.com/mctteam/mct/blob/4c578588c9ccb189654dd35f024ca6cf8cd1bb48/lib/base/init.js#L60) instead of setTimeout to get a more accurate timer function!
- use [mct.setTimeout(function, delay, intervalName)](https://github.com/mctteam/mct/blob/4c578588c9ccb189654dd35f024ca6cf8cd1bb48/lib/base/init.js#L60) instead of setInterval to get a more accurate timer function!
- use *delete mct.status.intervals[intervalName];* instead of clearInterval!

## Editor settings

If you want to add / edit files please use these editor settings:
- indent two spaces
- indent type spaces (not TAB)
- max. line length round about 100 chars
- break line type LF (Unix)!
- charset UTF-8

## Developer tools

node-webkit contains developer tools, which contain e.g. a console for log messages or a tab for ressources, like the Web SQL Database.

You have to change the package.json file in the project root folder, and set fullscreen to false and toolbar to true. You will get a window with the minimum screen size from the package.json file.

Click on the wheel in the upper right corner to open developer tools.

You can write debugging console log messages by using *console.log(variables)* in the javascript source. The console is accessible by using the button in the lower left corner of the developer tools window.

Or you can monitoring the Frames performance or the memory usage in the "Timeline" tab.

The developer tools offer a very powerful, in-depth tool for profiling too. Go to the "Profiles" tab to record CPU or memory heap profiles with usage statistics for every function / element.

If you click on a javascript file in the HTML document inside the "Elements" tab, you will get a source editor in the "Sources" tab. You can edit and save the files for temporary changes to test. Note: A reload or manual refresh of the application content will reset the changes to the hard drive version. So you have to trigger the changed functionality by an in-game control/action or a special key event.

Another idea is to make the game modification and balancing process more easy by adding a special game related [developer tool](https://github.com/MKelm/mct/issues/34).

## Change text styles

You can change all pixi.js text elements by using the [styles.json](https://github.com/MKelm/mct/blob/master/lib/display/txt/styles.json) file from [lib/display/txt](https://github.com/MKelm/mct/tree/master/lib/display/txt).

Each text style in the JSON-object has an alpha numeric key with an array containing three values:
- text size in pixels, for base resolution 1280x1024
- font name, like "Arial"
- font color, like "red"

## Change / add language texts

You can change existing game languages and you can add new languages by using JSON-Files in the [lib/display/txt/lngs](https://github.com/MKelm/mct/tree/master/lib/display/txt/lngs) folder for general text elements.

Note: The translation concept is still in progress, e.g. the translations of some game contents are located in json files located in lib/base. But the main, display related translations will still be avaialable in the display/txt folder.

A [language file](https://github.com/MKelm/mct/blob/master/lib/display/txt/lngs/en-US.json) has a name containing the language in two lower-case characters and the region in two upper-case characters. Each language file contains a JSON object with language text keys which contain a "lt" prefix and numeric values divided by dots, read more about it below. The text values are string values.

You have to use the same language text keys in every language file. If you want to enable another or a new language file, go to the display file [init.js](https://github.com/MKelm/mct/blob/master/lib/display/init.js) and change current language file in the related getJSON call to your selected file name.

If you want to change game content related translations look into lib/base folder, there are some JSON configuration files with special translation configurations, like lib/base/data/planets.json

### General language text keys

A language text key contains a "lt." prefix and numeric values divided by dots, e.g. "lt.0.0.0"
But you are free to use something like this "lt.titleMasterfunction1" too, if the handle describes the usage of the text well. The second solution might be preferred in future to improve the understanding of language text handles. Sound files use them too for references, like effects with "ef.handle".

## Change / add company names

All planets and technology fields have their own company names. Each field has 1000 random names currently. The names have been generated with this [tool](https://github.com/MKelm/mct/blob/master/lib/base/tools/namegen.html). But you can change and add company names as you like. Open a [names.json](https://github.com/MKelm/mct/blob/master/lib/base/data/planets/anuka/companies/hardware/names.json) file and change the strings of the array elements.

## Change / add graphic assets

If you want to change or add graphic assets be careful:
- all graphic assets should be designed for a 1280x1024 screen resolution
- the game will scale the assets in relation to this and the current screen resolution automatically
- you have to add all graphic assets to a sprite sheet, [more about that](http://www.codeandweb.com/what-is-a-sprite-sheet)
- if you do not want to use texture packer, you can use a [non-commercial tool](http://peepsquest.github.io/tutorials/creatingSpritesheets.html) too
- add your new graphic assets by using *new PIXI.Sprite.fromFrame("framename.png");*
- framename.png is the file name of the related asset in the [sprite_sheet.json](https://github.com/MKelm/mct/blob/master/lib/display/gfx/sprite_sheet.json)

### Make a high resolutions package

If you do not like the scaled images in a high resolutions like 1600x1200, because the base resolution is 1280x1024, you can add a high resolution package:
- you have to make all assets in a higher resolution optimized for 1600x1200
- you can add a new sub-folder in ["gfx"](https://github.com/MKelm/mct/tree/master/lib/display/gfx) like "high"
- add your graphics there and create a seperate [sprite_sheet.json](https://github.com/MKelm/mct/blob/master/lib/display/gfx/sprite_sheet.json) file in the "high" folder
- the sprite sheet should include the high resolution images only
- the file names of low resolution and high resolution versions must be the same
- edit the [display/init.js](https://github.com/MKelm/mct/blob/master/lib/display/init.js#L32) and change the *mct.display.width* value and *mct.display.height* value to your destination resolution
- change the path of the spritesheet.json in the [*mct.assetsToLoad*](https://github.com/MKelm/mct/blob/master/lib/display/init.js#L46) array to your "high" folder
- start the game with your high resolution graphics!

Note: It might be possible that some gfx of game objects have a higher resultion. The first example is the bird object, which uses animations. The gfx files for the animations have been designed to use them in the animation software. That needs images with a higher resolution, to use them well there. The later in game object uses a down-scale value to create a smaller object.

### Add widescreen support

The game does not support widescreen resolutions currently. But this is a start:
1st: Change [*mct.display.height*]((https://github.com/MKelm/mct/blob/master/lib/display/init.js#L33) to 720

That change will fix the screen width on widescreens, but after that not all screen elements at the top and bottom will be visible.

You have to add more changes into the display logic, to rearrange the elements on a widescreen in a proper way, and to keep all elements in the visible area.

Maybe the game will get a real layout manager in future to fix this problem.


## Change / add scene windows

You can change or add scene windows. Windows contains primitive layers with a background color and an optional border. You can set layer titles and menus with interaction buttons at different positions. To combine different layers in one popup you can use special window functions. The current aim is to add more content elements for a window by using more JSON configuration properties.

Look here for the [current logic](https://github.com/MKelm/mct/blob/master/lib/display/window.js) of the window builder and the available [JSON configuration](https://github.com/MKelm/mct/blob/master/lib/display/scenes/planet/windows/companies.json).

A good example on how to use window definitions inside the logic is located [here](https://github.com/mctteam/mct/blob/master/lib/display/scenes/planet.js#L72).