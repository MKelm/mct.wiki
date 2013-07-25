This article should contain information about details how to change different parts of the game to add own modifications in the game.

It needs a clear documentation of all parts of the game concept / logic / functions. Look into the [logic article](https://github.com/MKelm/mct/wiki/Logic) for that.

After that an modification API can be implemented into the game logic.

## Change text styles

You can change all pixi.js text elements by using the [styles.json](https://github.com/MKelm/mct/blob/master/lib/display/txt/styles.json) file from [lib/display/txt](https://github.com/MKelm/mct/tree/master/lib/display/txt).

Each text style in the JSON-object has an alpha numeric key with an array containing three values:
- text size in pixels, for base resolution 1280x1024
- font name, like "Arial"
- font color, like "red"

## Change / add language texts

You can change existing game languages and you can add new languages by using JSON-Files in the [lib/display/txt/lngs](https://github.com/MKelm/mct/tree/master/lib/display/txt/lngs) folder.

A [language file](https://github.com/MKelm/mct/blob/master/lib/display/txt/lngs/en-US.json) has a name containing the language in two lower-case characters and the region in two upper-case characters. Each language file contains a JSON object with language text keys which contain a "lt" prefix and five digits. The text values are string values.

You have to use the same language text keys in every language file. If you want to enable another or a new language file, go to the display file [init.js](https://github.com/MKelm/mct/blob/master/lib/display/init.js) and change current language file in the related getJSON call to your selected file name.