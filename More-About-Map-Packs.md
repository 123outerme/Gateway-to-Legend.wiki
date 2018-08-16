The Map-Pack Setup Wizard will help you make your own map-pack header file, but you will need to have created your tileset beforehand. You will need at least a unique map file for your map-pack. You can also add custom tilesets and map-pack-specific saves to your map-pack, and that will be covered below.

#### Note: Update with instructions for setup wizard

# Table of Contents
* [The File Setup](#the-file-setup)
* * [Map-Pack Header File](#map-pack-header-file)
* * [Maps](#maps)
* * [Custom Tileset](#custom-tileset)
* * [Custom Save](#custom-save)
* * [Scripts](#scripts)


***

# The File Setup 
## Map-Pack Header File
Your map-pack begins with a map-pack data file. This file holds all the data about your map pack, including where to find the other files of your map-pack, where to place the player upon a new game, which tiles correspond to which objects in-game, and more. This file is extremely important since it will define which maps you load, which tileset you use, which save you save to, and more.

#### General Information: Each tile is 48*48 pixels, and the player moves 6 pixels per keypress. Take that into account when figuring out where your player can spawn. You can spawn them off of the 48 pixel alignment, but make sure both X and Y numbers are multiples of 6, otherwise, things may not work as intended.

### Using the Map-Pack Header Wizard
Gateway to Legend comes packaged with a toolchain executable, which has several useful tools for mapmakers. One of these is the Map-Pack Creation Wizard, which helps you easily create map-pack header files. To use, select it from the menu after launching the toolchain. Input all the data you would like, such as file locations, XY coords for when the player starts, etc., and more. Once you've done that, a window will launch with your tileset on it, and instructions. You are to navigate the cursor to the tile it asks you to find (the player sprite, cursor sprite, etc.) and press Space once you are there. Repeat this process and eventually it will naturally quit. If you make a mistake, as of right now, press Enter before you complete the map-pack, and you will quit without writing anything to the file. More information can be found [here](Toolchain#map-pack-header-wizard).

### Making Your Own From Scratch
Your map-pack begins with a map-pack data file. On the first line, you must have a map-pack name. On the second, you must have the path to your maps file. On the third, tileset, and fourth, saves. On the fifth, sixth, and seventh lines, you must put the spawnpoint X, Y, and map number (which is `line number of the map - 1`), in that order. After that is tile equates. These are not necessary to do manually. See [Custom Tileset](Creating-Map-Packs#finding-the-tile-ids-of-your-sprites) below for more info, and see the [Toolchain page](Toolchain) for instructions on how to set this up. It's good practice to load your maps form the `maps` subfolder, the tileset from the `tileset` subfolder, and the saves from the `saves` subfolder. Here's an example.

### Sample Map-Data File - coolmaps.txt  

    1- Cool Maps
    2- maps/map.txt
    3- tileset/tileset.png
    4- saves/save.txt
    5- scripts/script.txt
    5- 64
    6- 64
    7- 0
    8- 18
    ...

Or, you can reuse assets like the main save (not recommended) and tileset (recommended for lazy developers or those without much art talent) like such:
### Sample Map File 2 - remix.bin  

    1- Remix Maps!
    2- maps/remix.txt    
    3- tileset/SDLSeekers48.png
    4- saves/MainGame.txt
    5- scripts/main.txt
    6- 48
    7- 48
    8- 1
    ...

#### Note:
The filenames for the tileset and save may change at any point. It's extremely not likely to after the full release, but be warned.

## Maps  
Your map-pack must include a map file, obviously. Maps are loaded in like such: first map -> top-most left-most map, second -> top-most next to left-most map, etc., wrapping around every 10. This means that map \#10 will be the right-most map of the first row, and \#11 will the be the left-most map of the next row. It's good practice to load maps from the `maps` subfolder, like I mentioned, to keep the working space of the game clear (and to make it easier for users to install future map-packs). Maps are in 2-byte (4 hex digit) format, the first byte being the event map, the second being the tiles on the ground. Use the map creator to quickly and easily create maps! To create and add maps to your map-pack, use the Map Pack Creator to build your own map, then copy the hex data outputted either to `output/output.txt` or to the console. More instructions [here](Toolchain#map-creator).

## Custom Tileset
Your map-pack can include a custom tileset. Please distribute your tileset with your map-pack. The tileset should be made of **48x48** tiles, and it should be formatted with rows of 8 tiles and columns of 16, so the size of the image of **768 x 384** px. Like I mentioned, you can load your tileset from wherever you want, since you specify the subfolder, but it's highly recommended to put your custom tileset in the `tileset` subfolder. The hexadecimal color value (`rrggbb`) for transparency is `#FF1CC6` (a light purple). The decimal values are `255, 28, 198`.  

## Custom Save
Your map-pack can include a custom save as well. You can save and load custom data to the save file. This lets you load various checkpoints, make sure one-time events have closed, etc. Don't worry about having users install a blank save - the game will automatically create a save file if the specified save file doesn't exist. It's highly recommended to load your save file from the `saves` subdirectory. However, the game will not create any new subdirectories, so make sure that whatever directory you load from, your player has it on their computer. It's highly recommended to use your own savefile; in fact, it's almost mandatory. Please try not to load the global save file or any other map-pack's save.

## Scripts
A script is a line of data stored into an extraneous file. This line describes a specific behavior that occurs at a certain X/Y position with W/H height and width. These lines describe everything from text-box appearances, boss behavior, warp gate entrance and exit locations, and more.

A script line is formatted as such:
`{type_index, mapID, x, y, width, height, extra_data}`
Although you will never have to study this, since there is a script editor.