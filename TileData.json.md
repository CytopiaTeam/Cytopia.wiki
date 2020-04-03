Properties:

| Property       | Required | DataType     | Description                                                                                                                                | Default |
|----------------|----------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------|---------|
|                |          | DataType     | Description                                                                                                                                | Default |
| "author"       | yes      | String       | The author of this item                                                                                                                    |         |
| "category":    | yes      | String       | The  category this item resides in\. Categories are used for the building menu in\-game and for sorting the items in the editors tree view |         |
| "description": | yes      | String       | Description of the item that is shown in it's details                                                                                      |         |
| "description": | yes      | String       | Description of the item that is shown in it's details                                                                                      |         |
| "id":          | yes      | String       | The ID of this item\. Must be unique and can be referenced in the code\.                                                                   |         |
| "power":       | no       | Int          | Power production of this item\. Negative values means power consumption\.                                                                  | 0       |
| "price":       | no       | Int          | How much it costs to place this building                                                                                                   | 0       |
| "title":       | yes      | String       | The items title\. It's shown ingame and in the editors tree\-view                                                                          |         |
| "upkeep cost"  | no       | Int          | Monthly cost to upkeep this building                                                                                                       | 0       |
| "water"        | no       | Int          | Water production of this item\. Negative values means power consumption\.                                                                  | 0       |
| "tag"          | yes      | String Array |                                                                                                                                            |         |
|                |          |              |                                                                                                                                            |         |
|                |          |              |                                                                                                                                            |         |
|                |          |              |                                                                                                                                            |         |
|                |          |              |                                                                                                                                            |         |
|                |          |              |                                                                                                                                            |         |




```cpp
BETTER_ENUM(TileType, int,
            DEFAULT,    // Default is for buildings and practically everything that'll be placed on the TERRAIN layer
            TERRAIN,    // Terrain itself
            WATER,      // Water terrain
            BLUEPRINT,  // Same as terrain, but gets placed on the BLUEPRINT layer
            AUTOTILE,   // Autotiling to itself, like roads, power lines, etc
            ZONE,       // Zones (rectangular placement)
            UNDERGROUND // same as AUTOTILE, but for the BLUEPRINT layer
)
```