See https://github.com/TeamPorcupine/ProjectPorcupine/issues/601.

## Furniture

## Power system

## Needs system

## Temperature



## Overlay (@FilippoLeon)

An Overlay is a color map assigning to each tile a color, representing a value (oxygen level, temperature, room, etc.) Overlays can be managed via LUA and xml.

### Modder level

#### Adding new overlay

The list of overlays is in "overlay_prototypes.xml". Each overlay, is a line like:
<Overlay id="oxygen" min="0" max="1" color_map="Jet">oxygenValueAt</Overlay>
For now only id, color_map and the Element content work:
 - id: unique name for the overlay (TODO: localize)
 - color_map: coloring scheme for the overlay (For now only "Jet", rainbow color, or "Random", random coloring)
   TODO: more colors
 - content of element: LUA function called to create overlay

The second file you want to edit is "overlay_functions.lua". This contains the actual functions called by the OverlayMap class. THe function returns, for each tile, a value between 0 to 255, representing a "grade" on the color_map scheme. E.g. for "Jet", 0 will be blue, 128 green and 255 red. Each function has the following signature:
- 1st parameter: "tile", on which to operate (return value at this tile)
- 2nd parameter: "world", a reference to the world instance (may be needed)
- return: value at "tile" between 0 and 255

TODO:
 - read min and max from xml to set proper bounds for the color map
 - localize the color map names?
 - add more colors

### Dev level 

TODO