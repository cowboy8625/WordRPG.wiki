## Tileset
The first step to creating a new map is to define a Tileset for it. A Tileset is a dict of properties in the following format:
(source: WordRPG\map\tiles.py)
``` python
BIOMES = {
    'village':{'movement':1, 'color':'red', 'alpha':'V', 'symbol':'±',
            'description':'YOU ARE IN A PEACEFUL VILLAGE',
            'resources':None,
            'font':{'fgcolor':'BLACK','bgcolor':'WHITE','style':'NORMAL'},
            'discovered':True
            },
```
* Full descriptions of these properties can be found in the Tile class docstring.
    * Each Tile must have a unique 'color' value in order for the Map.load_map() function to work correctly.
    * 'color' names and hex/rgb values correspond to [HTML color names](https://www.w3schools.com/colors/colors_names.asp)
* The Map.load_map() has a special-case handler for any Tile named 'path' in that it will automatically replace the Tile's 'symbol' and an appropriate ASCII character to build a connected path between all neighboring 'path' Tiles.
* There are no hard limits about the number of Tiles that must be defined or which colors have to be used to represent them.

## Map Source Image
Once a Tileset has been defined, you can create a new image that will be the source for all of the Tiles in a Map.
* The dimensions of this image can be any value and determine the final dimensions of the Table array that holds the columns and rows of Tile data in each cell.
* Because of the 8x16 pixel characters in the terminal window, map images should be twice as wide as they are tall in order to appear square on a screen
* Each pixel color in an image must correspond to a unique Tile 'color' in a Tileset.
* new map images should be saved as a .png in WordRPG\map\images

Our current test map for the world, which uses the BIOME Tileset:
* Map image - WordRPG\map\images\test_island2.png
* Tileset colorkey - WordRPG\map\images\color_key_biomes.png