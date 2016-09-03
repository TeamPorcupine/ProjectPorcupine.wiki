> _"Oof, that's a tough call"_ - Quill 18  

# [Milestone 0.1](Milestone-0.1)  

# Miscellaneous
### UI
* Modular UI - _@Dustinwloring1988_

> Since this is differnt then code driven UI I put it in a differnt section. Moving all UI objects out of the scene and loading them in at runtime. This way there easyer to change without modifing the scene. We still have a couple to go.

* ~~Code driven UI - _@TheAkashicTraveller_  [#404](https://github.com/TeamPorcupine/ProjectPorcupine/issues/404) [#420](https://github.com/TeamPorcupine/ProjectPorcupine/pull/420) [#472](https://github.com/TeamPorcupine/ProjectPorcupine/pull/472) [#659](https://github.com/TeamPorcupine/ProjectPorcupine/pull/659)~~ **DONE**

> I'm having a look into altering the UI to be code driven based on what Quill said in [this video](https://www.youtube.com/watch?v=TU0OkwE67hU) so that we don't need to change the scene in order to make UI changes.

* UI Sprites loaded from the StreamingAssets folder + Tooltip

> Moved the UI sprites out of the Unity asset bundle and made them be loaded from the StreamingAssets folder. Also added a nice Tooltip for the buttons (As stated in https://github.com/TeamPorcupine/ProjectPorcupine/issues/212) Hopefully this shouldn't conflict that much with TheAkashicTraveller's work  

* Progress bar in the information window when clicking on characters and machinery.

### Furniture and Inventory  
* Naming standards - _@racerand, @svmnotn_  

> We're working hard on implementing a naming standard for Inventory and Furniture, and would like comments on what we've done so far in [#505](https://github.com/TeamPorcupine/ProjectPorcupine/pull/505).  

* Hauling Revamp - _@crafty-geek, assistance welcome_

> Attempting to revamp how hauling jobs work, to:
  * Make characters prefer filling up stockpile slots with some of the same item to putting it down on an empty slot
  * Minimize/optimize the search space for dump-inventory type tasks
  * Make characters prefer to carry full loads in one trip, rather than making many trips carrying partial loads
  * Make characters look around their path for nearby to-be-stockpiled inventories of whatever they're carrying, and if there's room in their personal inventory, grab the stuff.
   * Considering other cases where "targets-of-opportunity" pathfinding might be useful; potential refactor into the pathfinding code rather than the inventory manager...

> See [#1090](https://github.com/TeamPorcupine/ProjectPorcupine/issues/1090)

### Character  
* Health System - _@FilippLeon, @gunthergun, @BeefEX_  

> Working on introducing Health system (https://github.com/TeamPorcupine/ProjectPorcupine/issues/544). Volunteers/Suggestions appreciated.  

### Gameplay 
* Trading System - _@sboigelot (anyone feel welcome to join)_  

> Working on a rimworld-like trading system: build a landing pad, trade ship comes and land, right click on a trade ship to issue a trade job and it open the trade interface. The traders are random variation on trader prototypes defined in xml. More info about the status available on the issue [#1075](https://github.com/TeamPorcupine/ProjectPorcupine/issues/1075). 

* Quest System - _@sboigelot (anyone feel welcome to join)_  

> Quest system is up and running, feel free to add more quest in the quest.xml. I can make a wiki explaining each properties of the quest prototype if needed (but they should be self explanatory), or just ping me for now ;)