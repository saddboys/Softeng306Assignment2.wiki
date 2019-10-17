(All meetings in UG4)

## INITIAL PLANNING STAGE
### 18/09/2019
Choosing a game type:
- City builder (see Electro-city)
- Tetrash -> Tetris inspired game
- Story based, Adventure game? Be in the future, and go back in time and fix issues in the past. Assassins creedish game.
- Survival games
- Wall-E like future apocalypse scenario.
- Real time where you have to fulfill orders before being overwhelmed
- Survival, Where a character tries not to die in the effects of climate change
- Factory game where you produce products and get score

### 20/09/2019 - 10:15am:
- Talking about meeting times - Discussing when everyone is available? Possibly Fridays, during lecture times,
- User type discussion
- Elaboration on game features
- Story discussion - A world set in sometime in the recent future
- Assets participation: Ernest possibly doing music, David doing the art
- Talking about who is presenting and what to present: David,Jin,Tao


### 23/09/2019 - 11:30am:
- Team presenting will write about slides
- Others will work on project plan

## DESIGN DOCS STAGE
### 27/09/2019 - 10:30am:
- Discussion on project structure
- Tile objects, containing terrain and building objects
- Terrain object
- building object containing the building's resource and CO2 output
- City object representing player, containing money, resources, temperature, CO2 etc.
- All buildings are linked to city CO2 output
- Event objects which are influenced by state of the city
- UI object with resource representation
- Map object for generation of map and collection of tiles
- Created the UML Diagram
- Created Lo-fi prototype
- Upon structure creation/deletion, set tile to have an in-progress state. (E.g construction site/destruction site on tile as opposed to complete structure)

- Questions
- Are all the tiles visible in the screen, or will we have some sort of scroll/zoom functionality (camera?)

### 30/09/2019 - 10:20am:
- Review UML diagram and lo-fi prototype
- Submit Design Docs
- Start coding.
- Things we need to do this week:
    - Interface - Everyone. This is working out the project skeleton so that we have the APIs that each of us can work with before the systems we depend on are implemented.
        - Map 
            - ask all the tiles' CO2 and money contributions.
            - register onclick tile event, get the tile that was clicked, and be able to add a structure to the tile.
            - register onAddStructure event, notify stats for stat changes.
        - Game
              - show end screen once turn reaches a certain amount.
    - Map & Tiles (2 people) - Brian & David
        - Finish simple map,
        - Simple map generation,
        - Implement tile class to take in terrain and structure.
        - Implement simple terrain and structures (classes and instances)
    - Game (2 people) - Jin & Ernest
        - Turns counter
        - Health & Scoring
    - Start menu screen and End screen (just a scene for now) (1 person) - Tao
        - Button to enter game
        - Overlays
    - Tile input - toolbar. (2 people) - Angela & Maggie
        - StructureFactory
        - Select, point and click.


## PROTOTYPE STAGE
### 1/10/2019

**Attendees: Everyone**

- Integrated map generation into skeleton.
- Encountered issues with inheriting from `MonoBehaviour` when it is not needed.
- First merge conflict with meta files' `guid`. Picking one of them works.
- The skeleton was missing the following:
    - A way to check if a toolbar button should be disabled (e.g. if the requirements to build a structure has not been met yet). The `StructureFactory` class should have a `bool CanStartBuilding(ref string reason)` method, which will perform its required checks (such as population requirement, turn count requirement, cost (wealth requirement), popularity requirement, quest requirement, etc. For some basic structures, their concrete `StructureFactory()` can always return true. For common structures that costs money and have other requirements, they can check for `City.Stats` requirements (where a reference to `City` can be obtained at construction time). This way is probably better to handle requirements logic for building structures onto tiles too, instead of the events approach where the requirement logic for a single structure is scattered all over the different classes.

### 04/10/2019 - 11:00am:

**Attendees: Everyone but Ernest (was present on Discord)**

- Discussion on everyone's progress and challenges.
- TODO List
- Make presentation slides
- Keep working on Implementations

### 07/10/2019 - 10:00am:

**Attendees: Everyone**

- Resolve merge conflicts
- Finish touches for prototype
- Presentation prep
- Play testing
- Finish prototype checklist

- 6:33pm
- Need to finish writing up the Prototype Checklist
- Need to merge everything together into master
- Build game and create new branch called PROTOTYPE
- Concerns: The user does not know how the end turn functionality works (Mainly because wealth did not decrement)
- Need to have sprites to represent 'iterim' structures, ones that have not been fully built, since structures and their effects are only applied at the next turn. 

09/10/2019 4:09pm
- Next steps
- Implement 2.5D via changing z values and adding a little outcrop to tile sprites
- UI colour
- Story events (dynamic vs fixed) we chose dynamic
- Character design prototypes
- Possible advanced features: map generation, achievement system

## FINAL GAME STAGE
### 14/10/2019 10:00am 
**Attendees: Everyone**
- Leaders for the week: Angela, Tao
- Everyone worked on different aspects of the game
- Maggie and Tao: Introductory story
- Angela: Sprites for toolbar
- Brian, David, Jin: Tile generation
- Ernest: Animation for updating of stats
- Change for the ending scene: Have a dialogue similar to the initial story introduction for the ending scenes. 

### 16/10/2019 10:00am 
**Attendees: Everyone**
- Merged completed components (start screen, dialogue)
- Continued to work on the game

### 17/10/2019 10:00am 
**Attendees: Ernest, Maggie, Brian**
- Continued to work on the game

### 18/10/2019 11:00am 
**Attendees: Ernest, Maggie, Brian, David(Chuyang), Tao, Jin**
- Continued to work on the game