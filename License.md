The node-webkit engine uses a [MIT license](https://github.com/MKelm/mct/blob/master/bin/LICENSE) which is compatible with the GPL and is located in the bin folder.

All MCT game files should contain a copyright header with a license statement for [GPLv3](https://github.com/MKelm/mct/blob/master/LICENSE).  
External libraries used by MCT can have another license, but they have to be compatible with the GPLv3. Have a look into the library files for that. Some img (image) folders might contain a Creative Commons [license](https://github.com/MKelm/mct/blob/master/lib/img/web/LICENSE), e.g. the web folder, to make the distribution of some images easier. But the CC 3.0 license is incompatible with functional GPLv3 game content. The web folder is a good example for a non-functional game content, because the files are not used by any function in the game. More about that [here](http://wiki.creativecommons.org/GPL_compatibility_use_cases).

The game can contain background music with a CC license, but sound effects need the game GPLv3 license, because they have a direct connections to game functions.

Wiki articles are files in the MCT wiki git repository. The wiki files / articles are licensed under the [GPLv3](https://github.com/MKelm/mct/blob/master/LICENSE) like the MCT game files.

Note: You can add own image files in lib/img/wiki if you have a fork of the MCT repository to link them in the wiki. These files are licensed under the GPLv3 too. Please send a pull request to make wiki links to wiki images in the main MCT repository possible. You can add wiki articles with external image links before that.