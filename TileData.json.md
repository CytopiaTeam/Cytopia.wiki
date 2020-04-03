Properties:


| Property       | Required | DataType | Description                                                                                                                                | Default |
|----------------|----------|----------|--------------------------------------------------------------------------------------------------------------------------------------------|---------|
|                |          | DataType | Description                                                                                                                                | Default |
| "author"       | yes      | String   | The author of this item                                                                                                                    |         |
| "category":    | yes      | String   | The  category this item resides in\. Categories are used for the building menu in\-game and for sorting the items in the editors tree view |         |
| "description": | yes      | String   |                                                                                                                                            | DEFAULT |
| "description": | yes      | String   |                                                                                                                                            | DEFAULT |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |
|                |          |          |                                                                                                                                            |         |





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