[Milestone 01 in Issue Tracker](https://github.com/TeamPorcupine/ProjectPorcupine/milestone/1)

## Game Design
- [X] [Basic Storyline Determined](https://github.com/TeamPorcupine/ProjectPorcupine/issues/431)
- [X] [Outside Environment Determined](https://github.com/TeamPorcupine/ProjectPorcupine/issues/1023)

## Debug  
- [X] [Add ULogChannel, ULogWarningChannel and ULogErrorChannel to ModUtils](https://github.com/TeamPorcupine/ProjectPorcupine/issues/711) - _@mikejbrown_  [#723](https://github.com/TeamPorcupine/ProjectPorcupine/pull/723)  

## Bugfixes

- [X] [Fix Load/Save](https://github.com/TeamPorcupine/ProjectPorcupine/issues/813) - _@koosemose_  

## [Feature set: Building the base](https://github.com/TeamPorcupine/ProjectPorcupine/issues/49)  

> "Don't be a jerk. Find some work!" - abackwood

- [ ] [Live Power System](https://github.com/TeamPorcupine/ProjectPorcupine/issues/602) - _@Grenkin1988_ [#949](https://github.com/TeamPorcupine/ProjectPorcupine/pull/949) [#968](https://github.com/TeamPorcupine/ProjectPorcupine/pull/968) [#1079](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1079)
> New power system is in place. Next would be save/load but I would prefer to wait with it before we finished or data format discussion.

- [X] Character able to walk on empty tiles

- [X] Character build floor incl. job creation for floor building

- [ ] Airlocks, (different door from internal doors or a small room with two doors that we frequently depressurize?)
> Airlock doors can be pressure locked, Air pump to depressurize/re-pressurize airlock room is in, need room logic to ease communication between doors and pump.

- [ ] Atmosphere requirement for some buildings

- [X] [No deconstruction of walls under pressure](https://github.com/TeamPorcupine/ProjectPorcupine/issues/685) - _@mikejbrown_ [#701](https://github.com/TeamPorcupine/ProjectPorcupine/pull/701)

- [ ] Path-finding logic to handle differentiating between inside and outside (Only exit the airlock when required)

- [ ] Job logic to handle bringing material for multiple constructions (Don't bring stuff for only one floor tile on each trip outside.

- [ ] Generate initial construction

- [ ] Expand atmosphere system. (Flow air between rooms)  

## Furniture and Inventory

- [X] [Vents] (https://github.com/TeamPorcupine/ProjectPorcupine/pull/1338)

- [ ] [Pipes] (https://github.com/TeamPorcupine/ProjectPorcupine/pull/1299)

> The basic system for utilities (pipes and cables) has been implemented. Functionality to connect grids is still needed, along with a Gas/Liquids (fluids) system.

## [New Job System(tm)](https://github.com/TeamPorcupine/ProjectPorcupine/issues/726)  

- [X] Replace Condition with Needs  

- [X] Split into 1 class per file

- [X] Create XML tag allowing for multiple inputs and outputs, plus provide the machine max and output ratio (use inventory prefab max stack size as default max)

- [X] Need to take walking into account. I.e. if you need ice and steel, go fetch one, drop it off, fetch second, drop it off. Different path from being able to carry both.

- [ ] Add code that can figure out if we need to drop off inventory or can pick up more

- [ ] Let the Character modify cost for path and action

- [X] Integrate into InventoryManager  

- [X] Add support for changes to InventoryManager that hasn't happened yet  

- [ ] Move jobs to rooms

- [ ] Create job manager

- [ ] Be able to batch and sort jobs intelligently

## [Artwork](https://github.com/TeamPorcupine/ProjectPorcupine/issues/607)  
- [X] Character - _@Tranberry_ [#684](https://github.com/TeamPorcupine/ProjectPorcupine/pull/684)

- [X] Metal Smelter - _@TheRiven_ [#679](https://github.com/TeamPorcupine/ProjectPorcupine/pull/679)

- [X] O2 Generator - _@TheRiven_ [#679](https://github.com/TeamPorcupine/ProjectPorcupine/pull/679)

- [X] O2 Compressor - _@TheRiven_ [#790](https://github.com/TeamPorcupine/ProjectPorcupine/pull/790)

- [X] Wall - _@spool5520 @Dormanil_ [#722](https://github.com/TeamPorcupine/ProjectPorcupine/pull/722) [#1123](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1123)

- [X] Door _@longtomjr_ [#733](https://github.com/TeamPorcupine/ProjectPorcupine/pull/733)

- [X] Airlock Door _@Yurgeta_ [#1329](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1329)

- [X] Floor

- [X] Cloning Pod - _@longtomjr_ [#1005](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1005)

- [X] Power Cell Press - _@dusho_ [#1084](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1084)

- [X] Power Generator - _@Tranberry_ [#1158](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1158)

- [X] Copper Wire - _@dusho_ [1439](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1439)

- [X] Raw Iron - _@TheRiven_ [#1028](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1028)

- [X] Steel Plate - _@TheRiven_ [#1028](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1028)

- [X] Ice - _@TheRiven_ [#1316](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1316)

- [X] Uranium - _@TheRiven_ [#1042](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1042)

- [X] Vents - _@Tranberry_ [#1379](https://github.com/TeamPorcupine/ProjectPorcupine/pull/1379)

### Miscellaneous

 - [ ] [Git branch naming conventions (git-flow)](https://github.com/TeamPorcupine/ProjectPorcupine/issues/694)