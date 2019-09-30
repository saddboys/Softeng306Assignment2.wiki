18/09/2019
Choosing a game type:
- City builder (see Electro-city)
- Tetrash -> Tetris inspired game
- Story based, Adventure game? Be in the future, and go back in time and fix issues in the past. Assassins creedish game.
- Survival games
- Wall-E like future apocalypse scenario.
- Real time where you have to fulfill orders before being overwhelmed
- Survival, Where a character tries not to die in the effects of climate change
- Factory game where you produce products and get score

20/09/2019 - 10:15am:
- Talking about meeting times - Discussing when everyone is available? Possibly Fridays, during lecture times,
- User type discussion
- Elaboration on game features
- Story discussion - A world set in sometime in the recent future
- Assets participation: Ernest possibly doing music, David doing the art
- Talking about who is presenting and what to present: David,Jin,Tao


23/09/2019 - 11:30am:
- Team presenting will write about slides
- Others will work on project plan

27/09/2019 - 10:30am:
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

30/09/2019 - 10:20am:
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