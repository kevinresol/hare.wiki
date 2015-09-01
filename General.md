## Game config?

TODO

## Asset folder structure

The following folder structure is the suggested structure and is adapted by the default HaxeFlixel implementation. Custom implementations can feel free to apply their own structure.

```
.
└── assets
    ├── data
    |   ├── map
    |   |   ├── 0001-intro.tmx
    |   |   ├── 0002-office.tmx
    |   |   └── 0003-pantry.tmx
    |   └── script
    |       ├── 0001-0001-myevent.lua
    |       ├── 0001-0002-myevent.lua
    |       └── 0002-0001-myevent.lua
    ├── images
    |   ├── image1.png
    |   └── image2.png
    ├── music
    |   ├── tbc
    |   └── tbc
    └── sound
        ├── tbc
        └── tbc
```

## Map Format

[Tiled Map Editor](http://www.mapeditor.org)

| Layer Name | Layer Type | Descriptions |
| -------- | -------- | ---- |
| Passage Info | Tile| (not rendered) contains information about passage (e.g. mark an tile passable from left but not from top/bottom/right) |
| Objects | Object | contains objects (events are objects), see "Object Layer" section below about the layering|
| Above | Tile | rendered above the characters |
| Below | Tile | rendered below the characters |
| Walls and Floors | Tile | always below objects and characters |

### Object Layer (Not fully implemented yet)

There is only one object layer in the map, however, the rendering order of objects can be controlled by the "layer" property. Default value is 2.0

| Layer | Rendered at... |
| ---- | ---- |
| 0 | just above "Walls and Floors" |
| 1 | just above "Below" |
| 2 | just above Characters |
| 3 | just above "Above" |

If layer &lt; 0, it will be rendered below "Walls and Floors" which is essentially invisible most of the time unless you have transparent tiles. Overlapping objects can be rendered correctly by controlling the layer number (e.g. 1.6 and 1.7)


### Event Tile

Event is just an object (with `type = "event"`) and can be put in the object layer. 

Properties of an event object:

| Property | Value |
| ---- | ---- |
| type | `event` |
| trigger | `autorun` or `parallel` or `bump` or `overlap` or `nearby` or `action` (default is `action` if not specified) |
| scriptId | lua script ID for current level (default is `event object id` if not specified)|

### Event Trigger

| Trigger Type | Triggered when...|
| ---- | ---- |
| action | player press enter while he is next to and facing the event |
| bump | player bumps into (attempts to move into) the event, no matter the event tile is passable or not + trigger condition for "action"|
| overlap | player overlaps an event, the event must be passable |
| nearby | player is next to an event (can be triggered by a moving event) |
| autorun | every frame (if it is not already running), disable movement and block other events |
| parallel | same as autorun except movement is not disabled and other events can still trigger|

In Tiled, every object is assigned an unique ID. RPG Engine will use this ID to look for the corresponding script of the event. Name the script file as "xxxx-yyyy-myevent.lua" where xxxx  is the map ID and yyyy is the object ID in four digits (e.g. `0001`).

### Player Starting Point

An object with `type = "player"` must be placed in map 1 (i.e. 0001-mymap.tmx)

## Save Format

Haxe-serialized string. Refer to SaveManager class.
