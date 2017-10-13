To create a map-pack, you must follow these instructions. You will need at least a map file for your map-pack. You can also add custom tilesets and map-pack-specific saves to your map-pack, and that will be covered below.  

# File Setup  
## Map-Pack Header File
Your map-pack begins with a map-pack data file. On the first line, you must have a map-pack name. On the second, you must have the path to your maps file. On the third, tileset, and fourth, saves. On the fifth and sixth lines, you must put the tile ID that corresponds to your player sprite and your cursor sprite, in that order. See [Custom Tileset](Creating-Map-Packs#finding-the-tile-ids-of-your-sprites) below for more info. It's good practice to load your maps form the `maps` subfolder, the tileset from the `tileset` subfolder, and the saves from the `saves` subfolder. Here's an example.  

### Sample Map-Data File - coolmaps.txt  

    1- Cool Maps
    2- maps/map.txt
    3- tileset/tileset.png
    4- saves/save.txt
    5- 16
    6- 17

Or, you can reuse assets like the main save (not recommended) and tileset (recommended for lazy developers) like such:
### Sample Map File 2 - remix.bin  

    1- Remix Maps!
    2- maps/remix.txt    
    3- tileset/SDLSeekers48.png
    4- saves/MainGame.txt
    5- 12
    6- 31

#### Note:
The filenames for the tileset and save may change at any point.

## Maps  
Your map-pack must include a map file, obviously. Maps are loaded in like such: first map -> top-most left-most map, second -> top-most next to left-most map, etc. It's good practice to load maps from the `maps` subfolder, like I mentioned, to keep the working space of the game clear (and to make it easier for users to install future map-packs). Maps are in 2-byte (4 hex char) format, the first byte being the event map, the second being the tiles on the ground. Use the map creator to quickly and easily create maps! To create and add maps to your map-pack, use the Map Pack Creator to build your own map, then copy the hex data outputted either to `output/output.txt` or to the console.


## Custom Tileset
Your map-pack can include a custom tileset. Please distribute your tileset with your map-pack. The tileset should be made of **48x48** tiles, and it should be formatted with rows of 8 tiles and columns of 16, so the size of the image of **768 x 384** px. Like I mentioned, you can load your tileset from wherever you want, since you specify the subfolder, but it's highly recommended to put your custom tileset in the `tileset` subfolder. The hexadecimal color value (`rrggbb`) for transparency is `FF1CC6` (a light purple-pink). The decimal values are `255, 28, 198`.  

### Finding the Tile IDs of Your Sprites  
Knowing the tile IDs for your sprites is very important. It's integral to setting up your map pack properly, so that the player and cursor sprites are properly used as the player and cursor, for example. You can use the formula `8 * (column - 1) + row - 1` to find which tile ID a certain tile is. For example, if I have the top-left-most tile, which is in the first column and row, I plug it into the equation, so I would replace `column` and `row` both with 1, giving the following result:  

    8 * (1 - 1) + 1 - 1
    0 + 0 == 0  

Or tile ID 0. And if you wanted the sprite just underneath:  

    8 * (1 - 1) + 2 - 1
    0 + 2 - 1 == 1

Or tile ID 1. You hopefully get the picture.
## Custom Save
Your map-pack can include a custom save as well. You can save and load custom data to the save file. This lets you load various checkpoints, make sure one-time events have closed, etc. Don't worry about having users install a blank save - the game will automatically create a save file if the specified save file doesn't exist. It's highly recommended to load your save file from the `saves` subdirectory. However, the game will not create any new subdirectories, so make sure that whatever directory you load from, your player has it on their computer. It's highly recommended to use your own savefile, in fact it's almost mandatory. Please try not to load the global save file or any other map-pack's save. More info soon.