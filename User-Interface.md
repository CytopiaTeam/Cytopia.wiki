For the user interface there's a JSON file:
resources/data/UILayout.json

Each object is a new ui element.


#### The attributes:

    Type = std::string
The type of the ui element that should be defined here. See list below.
        
    ActionID = int
The action which the button should perform. see list below.
        
    GroupID = int
The group ID this element belongs to. 0 for no-group. Used for toggling visibility of groups of ui elements
    
    Position_x = int
    Position_y = int
Position, where the element should be placed

    TooltipText = std::string
<Optional paramter> Not impelmented yet! Tooltip that should be shown when hovering over this ui element.

    Layout = std::string
Not implemented yet! Where the element should be placed. See list below

    ParentOfGroup = int
<Optional paramter> Use together with actionID 1 to toggle the visibility of the group defined here
 
Specific elements for following ui elements
**ImageButton**

    SpriteID = int
Sprite ID for the UI Element to draw. 
        "TooltipText": "Construction",
        "Type": "ImageButton"


Specific, mandatory elements for following ui elements
**TextButton**


    Height = int
    Width = int
Size of the ui element

Specific, mandatory elements for following ui elements
**TextButton, Text** 

   Text = std::string
Text that should be displayed for this UI element
### List of available UI Elements

#### Button
A button with an image. 

Example:
`
{
 "ActionID": 1,
 "GroupID": 0,
  "Layout": "BottomMenu",
  "ParentOfGroup": 1,
  "Position_x": 400,
  "Position_y": 520,
  "SpriteID": 0,
  "TooltipText": "Construction",
  "Type": "ImageButton"
}
`

#### TextButton

A Button with text. A rectangular button shape is drawn for that element automatically.

Example:
`
    {
        "ActionID": 4,
        "GroupID": 2,
        "Height": 40,
        "ParentOfGroup": 0,
        "Position_x": 300,
        "Position_y": 300,
        "Text": "Quit Game",
        "Type": "TextButton",
        "Width": 200
    }
`

#### Text
Simple Textfield

`
    {
        "GroupID": 0,
        "Position_x": 20,
        "Position_y": 20,
        "Text": "Awesome Text",
        "Type": "Text"
    },
`
#### Frame
A Frame that can be used as a background for a menu

Example:
`
{
  "GroupID": 2,
  "Height": 400,
  "Position_x": 250,
  "Position_y": 100,
  "Type": "Frame",
  "Width": 300
},
`

Example:
`    
{
 "GroupID": 0,
 "Position_x": 20,
 "Position_y": 20,
 "Text": "Awesome Text",
 "Type": "Text"
}
`


### List of available Action IDs

-1. Do nothing, allow clicks on the gamefield through this ui element

0. (default) Do nothing, but don't allow clicks on the gamefield through the UI element
1. toggle visibility of all UI elements with the group ID specified in the "ParentOfGroup" attribute.
2. change terrain edit mode to raise
3. change terrain edit mode to lower
4. quit the game

### List of available Layout modes (not yet implemented!)

_BottomMenuExpansionGroup_ - Expandable object of the bottom bar

### List of available UI Elements
* ImageButton
* TextButton
* Text