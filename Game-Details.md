# Game Details


### Ground Tiles

Add ground decoration tiles. 
With ground decoration, it's possible to have buildings with a transparent floor to choose from a multitude of ground decoration tiles.
The json property groundDecoration (string array) defines if the building should place a ground decoration tile on the GROUNDDECORATION layer. See [TileData.json documentation](https://github.com/CytopiaTeam/Cytopia/wiki/TileData.json) for details. 

Behavior:
- If more than one tileID is specified and a random tile id is chosen and placed beneath this building upon placement.
- Demolishing a building will also demolish ground decoration
- Ground decoration is always overplacable
- Ground decoration is placed in a rectangular selection
- Placing a building on existing ground decoration that has groundTileDecoration specified in json will overwrite the existing decoration.
- Placing decoration on a building, no matter the size, will replace all the ground decoration underneath it.