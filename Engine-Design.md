
## Tile Drawing 

Tiles have both a srcRect and destRect property.
The srcRect property determines, which portion of the Spritesheet will be used. (clipped) 
The destRect determines, where the sprite will be drawn on the screen.  
Also see https://wiki.libsdl.org/SDL_RenderCopy

## Tile Selection

Isometric math can't convert screen to isometric coordinates, since we don't have access to node height information. We can only convert screen coordinates without height information.

To compensate this, we perform a basic hitcheck first. the screencoordinates are tested, if they're in the destrect of a texture. For performance, we don not perform a hitcheck on ALL tiles, but only on those which which are in the same column as the click

[[https://github.com/CytopiaTeam/Cytopia/blob/master/data/images/height-description.png|alt=heightdescription-image]]



[[https://github.com/CytopiaTeam/Cytopia/blob/master/data/images/image0.png|alt=hitcheck-image]]