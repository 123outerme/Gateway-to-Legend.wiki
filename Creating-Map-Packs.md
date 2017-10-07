To create a map-pack, you must follow these instructions. You will need at least a map file for your map-pack. You can also add custom tilesets and map-pack-specific saves to your map-pack, and that will be covered below.  

## File Setup
Your map-pack begins with a map data file. On the first line, you must have the path to your tileset. It's good practice to load your tileset from the `tileset` subfolder. On the next line and for as many maps as possible, you must have a plain-text hexadecimal 600-length string. Each one must end with a linebreak. Here's an example.  

### Sample Map File - maps.bin  

    1- tileset/tileset.png
    2- saves/save.txt
    3- <hex string>
    4- <hex string 2>
    5- <etc.>

Or, you can reuse assets like the main save (not recommended) and tileset (recommended for lazy developers) like such:
### Sample Map File 2 - remix.bin  

    1- tileset/SDLSeekers48.png
    2- saves/MainGame.txt
    3- <hex string>
    4- <hex string 2>
    5- <etc.>

#### Note:
The filenames for the tileset and save may change at any point.

## Custom Tileset
Your map-pack can include a custom tileset. Please distribute your tileset with your map-pack. The tileset should be made of 48x48 tiles, and it should be formatted with rows of 8 tiles and columns of 16, so the size of the image of 768 x 384 px. Like I mentioned, you can load your tileset from wherever you want, since you specify the subfolder, but it's highly recommended to put your custom tileset in the `tileset` subfolder. It's also highly recommended to make the 2nd column, first and second sprites down be the player sprite and the arrow.

## Custom Save
Your map-pack can include a custom save as well. You can save and load custom data to the save file. This lets you load various checkpoints, make sure one-time events have closed, etc. Don't worry about having users install a blank save - the game will automatically create a save file if the specified save file doesn't exist. It's highly recommended to load your save file from the `saves` subdirectory. However, the game will not create any new subdirectories, so make sure that whatever directory you load from, your player has it on their computer. More info soon.