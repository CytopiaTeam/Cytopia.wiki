# How to get your images into the game (for graphics artists)

This guide will demonstrate how to get your imagery into Cytopia. It'll start with just getting any imagery into your own local copy of the game and then will go into how to upload images to github so that they can be reviewed and added to the master branch. If this all seems like too much, just chuck your images up on the uploads channel in the discord and someone will get around to uploading them at some point (hopefully).

Through out this guide I will refer to the _Cytopia_directory_. This is the directory that you have the cytopia source code in (you do have the source code, don't you?), though for add stuff to your local game, just having a cytopia install should be enough.

## Step 1: Adding imagery to your local game.

Cytopia retrieves it's imagery from a directory that can be found at _Cytopia_directory_/resources/images/... in there you will find a buildings directory which has directories for all the different categories of buildings. Put your image in the directory that corresponds to the type of building that it is. 

Preferably images should be named using this convention: 

_type_widthxheight_building_name_author_
- Type is one of res, com, ind, farm, flora, bd (there are a couple more if you look through the image directories)
- widthxheight is the width and height of the building in cells eg 1x1
- building_name is the name of the building (whatever you want that's unique) with _underscores_ instead of spaces between words
- author is a two letter identifier that lets people know who made this image. Eg Bangboom becomes bb (chosen arbitrarily)

Some example file names are: 
bd_1x1_BlankPlatform_kt.png
res_1x1_favela1_RF.png
ind_3x3_chemical_industrie_FN.png

The images should all be pngs.

Once your image is in the corresponding directory you need to add the tile to _Cytopia_directory_/resources/data/TileData.json

If you open this file, you'll see that it's big! It contains an entry for all building images that are in the game. The layout is pretty self explanatory, it's called JSON (JavaScript Object Notation) and there's heaps of info on it on the internet but it's basically key-value pairs that are separated by a colon (:) and are inside an object denoted by the braces ({}). What does all this mean? Basically that you want to copy-paste one of the other entries and change the data in the pasted entry to suit your own. 

Here's an example: 
![](http://tinyimg.io/i/Wbz5rY0.png)

In this image, the last entry in TileData.json is being highlighted. Notice that everything is between the pair of braces and that the initial comma is being copied to (the commas separate the objects). Then paste the new entry below the closing brace but before the closing square bracket and then change all the data to suit the new building. Like this: 
![](http://tinyimg.io/i/zA8u2Ry.png)

For reference the fields that are required are: 
- author : this is the authors name
- category: this is the category and should be Residential, Commercial, Industrial, Farm, Flora, Decoration
- description: Some description of the building
- id: Some id (generally the file name without the extension)
- power: This is 0 because it's not implemented yet
- price: also 0 because not implemented yet
- tiles: This is another object that contains further info
- tiles - clip_height: this is the height of the image in pixels
- tiles - clip_width: this is the width of the image in pixels (this will be generally be divisible by 16 or 32 in the case of square buildings)
- tiles - count: this is the number of different frames this building has. It will only be required if your building has different rotations. None square buildings will require a count of 2 or 4 images but square building generally only need one.
- tiles - fileName: this is the path to the image file that will be displayed for this image relative to the _Cytopia_directory_.
- title - This is whatever title you want to give this building
- upkeep cost: 0 because unimplemented
- water: 0 because unimplemented

Once you have added an entry to TileData.json, you should start up Cytopia and start a new game. If the new game map loads then everything has gone well. If the game crashes then something is messed up in your new entry. Check that you have the correct filename, that there is a comma between the last entry and the new one and that everything is surrounded by " (except power, price, count, upkeep and water). 

Your new building is now in your local game, though the UI currently makes it hard to know what building you've got selected, if you want to find your new one you might just have to try placing random buildings until you find the right one but remember that for the big categories (res and com) there are buttons that run off the end of the screen and your building could be one of them, so you'll never find it. Hopefully this will be fixed soon. 


## Step 2 - Using git to get your image into the master branch. 




