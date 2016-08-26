_**TODO: Move to Roadmap**_

So the point of this page is fairly simple, it's a place for contributors to share what they are working on so that we don't get multiple people working on the same thing. Or so that we can co-ordinate and work on the same thing collaboratively for example in the same fork before merge in into the main. 

##UI
###Code driven UI - @TheAkashicTraveller
I'm having a look into altering the UI to be code driven based on what Quill said in [this video](https://www.youtube.com/watch?v=TU0OkwE67hU) so that we don't need to change the scene in order to make UI changes.


###UI Sprites loaded from the StreamingAssets folder + Tooltip .- https://github.com/frankitox16/ProjectPorcupine/tree/ui-mod

Moved the UI sprites out of the Unity asset bundle and made them be loaded from the StreamingAssets folder.
Also added a nice Tooltip for the buttons (As stated in https://github.com/TeamPorcupine/ProjectPorcupine/issues/212)
Hopefully this shouldn't conflict that much with TheAkashicTraveller's work

## Furniture and Inventory

### Naming standards - @racerand, @svmnotn
We're working hard on implementing a naming standard for Inventory and Furniture, and would like comments on what we've done so far in [#505](https://github.com/TeamPorcupine/ProjectPorcupine/pull/505).

## Character

### Health System - @FilippLeon, @gunthergun, @BeefEX ?

Working on  introducing Health system (https://github.com/TeamPorcupine/ProjectPorcupine/issues/544). Volunteers/Suggestions appreciated.

## Gameplay

### Trading System - @sboigelot (anyone feel welcome to join)

Working on a rimworld-like trading system: build a landing pad ([#428](https://github.com/TeamPorcupine/ProjectPorcupine/pull/428), [#627](https://github.com/TeamPorcupine/ProjectPorcupine/pull/627)), trade ship comes and land (TODO), right click on a trade ship to issue a trade job ([#658](https://github.com/TeamPorcupine/ProjectPorcupine/pull/658)) and it open the trade interface ([#386](https://github.com/TeamPorcupine/ProjectPorcupine/pull/386)). The traders are random variation on trader prototypes ([#625](https://github.com/TeamPorcupine/ProjectPorcupine/pull/625)) defined in xml.