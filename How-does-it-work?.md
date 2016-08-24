See https://github.com/TeamPorcupine/ProjectPorcupine/issues/601.

## Furniture

## Power system

## Needs system

## Temperature

### Mod level

The functions:

`void SetTemperature(int x, int y, float temp)`
`void ChangeTemperature(int x, int y, float incr)`
`float GetThermalDiffusivity(int x, int y)`
`void SetThermalDiffusivity(int x, int y, float coeff)`
`void ChangeThermalDiffusivity(int x, int y, float incr)`

are exposed to LUA. They should be used to change the temperature and the thermal diffusivity of the objects.
 - The "temperature" is in K, ranges from 0 (the empty space) to Infinity.
 - The "thermal diffusivity" represents how "heat" "travels" trough the object. The value must be between 0 (no heat exchange) to 1 (maximum flow rate).

In Xml, one can set the "thermal diffusivity" of an object. By default it is 1 (air, non blocking object). But it is likely for walls to have a value very close to zero (but not zero: they may leak a bit of heat).

To set the thermal diffusivity you can specify the Xml parameter in "Furniture.xml":

`         <Params>`
`           <Param name="thermal_diffusivity" value="0.0" />`
`         </Params>`

TODO:
 - register sinks and sources (via LUA or C#)
 - an "OnTemperatureUpdate" event for temperature changes (cf. )

### Dev level

Temperature is mainly implemented in the standalone "Temperature" class. It is stored as an array of floats.

##[Localization](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/Localization#using-the-localization-system)


## Overlay (@FilippoLeon)

An Overlay is a color map assigning to each tile a color, representing a value (oxygen level, temperature, room, etc.) Overlays can be managed via LUA and xml. This is done via a "color map" that assign to each value in an interval (say btw. 0 and 255) to a color. Temperature, for instance, can go from blue (cold, value 0) to red (hot, value 1000). This is a "Jet" map. The coloring of each individual room is best done with a "Random" coloring.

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

You can edit the method:

`    public static Color32[] ColorMap(OverlayDescriptor.ColorMap colorMap,`
`                                     int size = 256, byte alpha = 128)`

Just add a new enum to OverlayDescriptor.ColorMap, and fill the switch() conditional. THe function returns an array of Colors (Color32) of size "size" with alpha channel "alpha".
TODO


***


## Adding UI Dialog Box
### How To make a new Dialog Box

* Make a empty scene.
* Make your dialog box in here then save the prefab to the Resource Folder.
* Delete the new scene you made.
* Open the DialogBoxManager and copy a box of code that made and input your new info there.

### How to open your dialog box (from a button)

* Put a script on your dialog box the derived from DialogBox.
* Get a reference to DialogBoxManager.
* Call that with get component your reference name for DialogBoxManager. 
* Then the reference your script name with "." showdialog.
* Done.

***

## Adding UI Buttons (Temporary)
https://github.com/TeamPorcupine/ProjectPorcupine/pull/707 - Is a PR to do the same with menu as we did with dialog boxes.

### How To make a new Button on a panel.

* Make a prefab of the button
* Save it in the resource folder
* Now in the MenuController script instantiate the button and make the bottom menu the parent.
