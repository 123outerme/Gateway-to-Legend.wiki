To create a map-pack, you must follow these instructions. You will need at least a map file for your map-pack. You can also add custom tilesets to your map-pack, and that will be covered below.  

## File Setup
Your map-pack begins with a map data file. On the first line, you must have the path to your tileset. It's good practice to load your tileset from the `tileset` subfolder.## #  On the next line and for as many maps as possible, you must have a plain-text hexadecimal 600-length string. Each one must end with a linebreak. Here's an example.  

### Sample Map File - maps.bin  

    1- tileset/tileset.png
    2- <hex string>
    3- <hex string 2>
    4- <etc.>

## Custom Tileset
Your map-pack can include a custom tileset. Please distribute your tileset with your map-pack. The tileset should be made of 48x48 tiles, and it should be formatted with rows of 8 tiles and columns of 16, so the size of the image of 768 x 384 px. Like I mentioned, you can load your tileset from wherever you want, since you specify the subfolder, but it's highly recommended to put your custom tileset in the `tileset` subfolder.