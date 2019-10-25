## Phase 1: Inception.

We decided on a project which we all wanted to work on in order to provide stability to the product vision at the initial stages. Our logic was that a popular project will improve future vision and architecture of the project's features. In addition to this, once we had made the choice of our game genre, we expanded upon what of the provided design features could be reasonably achieved within the given time-frame. The features we decided upon initially were: custom assets and sounds, a 2.5D game, and possible monetisation options.

We decided in the next phase, we would begin to plan the project structure - in particular the class structure.

Due to this, the first phase went smoothly for our project: we had followed the RUP process within a phase successfully.

## Phase 2: Elaboration. 

During phase two, we planned the structure of the game; what classes we needed and how they would interact. This was done by considering, in more detail, what features the game would have. Since we have already decided the scope of the project, phase two was all about which classes were responsible for which feature (building, stat calculation, event handling etc.). 

As we were developing the architecture, we kept in mind different possibilities' viability in terms of code flexibility. This was part of our architectural stability evaluation and risk minimisation; a risk we account for was that code would be difficult to adjust due to inconsistent handling of related features (for example, the build function could be split between the map and the toolbar, and this may cause confusion). Therefore, the architecture planning was to minimise this.

The requirements were mostly considered in the previous phase, but the details of our implementation of these requirements were considered in more detail while we planned the architecture. For example, we considered how we would structure the scoring, and we discussed how to implement a story that would satisfy the climate change mapping required.

Once we were satisfied with the architecture, we have agreed that the game's vision was achievable. We could then move on to the next phase, where we began implementation. Phase 2, in general, worked well in creating a detailed implementation plan, which formed a good base for the rest of the project.

## Phase 3: Construction #1.

Moving on to the first iteration of this project implementation, following the software architecture set up, we decided to divide the team into three pairs: primarily, the work allocation for the basic prototype is structure, stats, and toolbar. One person handles the start and end scenes. Because we were going to have a relatively short period of the construction phase, the final project will be built onto the prototype. Therefore it is essential to manage the team well and perform at a high standard individually.  The development team was implementing the code while getting familiar with development tools. The first phase primarily aimed to get basic features to work independently and test separately on each functionality. However, as some of the features are interrelated, it took some effort to refine the software architecture.

For example (the following is an excerpt from an internal memo which may be of interest to you), we were thinking about changing the interface a little bit. This is regarding which class is responsible for checking whether a structure can be built.
Before: The tile has a `StructureBuildRequest` event, which notifies all other classes to check whether a given structure can be built on a given tile. I.e., the logic for the structure's requirements is spread across everything but the `Structure` class or the `StructureFactory` class - which is weird sounds hard to maintain. After: The toolbar calls a `StructureFactory`'s `CanBuild` method to see if the toolbar button should be greyed out or not. When a tile is clicked, the toolbar calls the `StructureFactory`'s `CanBuildOn(tile)` method to see if it should allow the structure to be built. I.e., the logic for the structure's requirements is now all in the structure type's concrete `StructureFactory` implementation. For the `StructureFactory` implementation to get the needed data to check the requirements, it could, for example, have a `City` argument in its constructor and keep a reference to `City.Stats`. For the `CityMap` class, which does not have a reference to `City`, nor does it need to check requirements, it could call the concrete `StructureFactory` default constructor.  

This is very well done and sets the fundamentals of the backend structure logic. The toolbar that uses the structure also can be tested at this stage because of the stable structure logic. 

However, there was something that we could have done better. We were focusing on implementing codes on different branches, but we overlooked merge conflicts on GitHub and had no experience in merging game scenes. Therefore it took over half-day to combine work to one branch. From this experience, we learnt several tricks to reduce the chance of merge conflicts and make merging a smoother process. This includes working on a copy of the scene and designating a single person to touch the "master" game scene at any one time.    

## Phase 4: Construction #2.

This phase follows on from Phase 3. Once we were satisfied with the basic functionality in the second phase, we worked on developing more complex features that were required for the delivery of the prototype. The features that were added were: the money system, the event system, increasing complexity of tiles, implementing simple events, and making the UI elements interactable. 

Although many of these features were implemented concurrently, we used different branches for each feature so as not to create merge conflicts. Learning from the issues we had with merging in Phase 3, in Phase 4 we tested the functionality to ensure that it did not break the existing build before merging into the master branch. The development team would also pull from master regularly to ensure their working branch was up to date, which also allowed them to test the features they were working on with any additional features. Working in this way made it easy to identify any issues early on so that they could be fixed as they were encountered. 

The end of the phase required us to deliver a working prototype, so more emphasis was placed on playtesting the game and identifying errors, and fixing them if they were critical. However, due to the time pressure, we could not fix all issues, and instead noted down any non-critical problems and modifications as issues to complete in the following phases.

The iterative nature of RUP worked well for us in this phase, because it made sure that we were focused on the core functionality since we needed to create a working prototype. The testing we did to ensure that our prototype was functional also helped us discover improvements and minor fixes that needed to be made, so provided direction for the following phase. 


## Phase 5: Construction #3.

The final game was built on the prototype. Based on the feedback from the prototype, we extended some features to enhance the game experience and added additional features.  Some design decisions were made to ensure the game works as expected without significant problems that would affect user experience. For instance, the story event manager will observe if the dialogue has finished; this ensures that the event request will be thrown after dialogues. This logic was added to the story event manager in this phase. As mentioned, the development of dialogues and dialogue manager was later on used for the tutorial implementation. All of these implementations demonstrated the reusability of software code and the iteration of each construction phase. 

Level generation was implemented in the last iteration of construction. We decided to do a fix level generation for this game. Therefore a lot of commonalities between each level with varieties. To make the next level more challenging, engaging, and less repetitive, we randomly generated many tiles and constrained the number of tiles within some areas to make the game more realistic. 

The animations and storyline served for serious mapping that was also further developed from the prototype. 

All of the three construction phases show the software will iteratively progress through.

## Phase 6: Transition.

And, finally, the game is set up on the web.

Overall, being able to see everything fit together has been satisfying, and the incremental and iterative nature of RUP allowed us to build such a complex system with confidence. An important aspect to note was that the iterative development environment provided us the confidence to explore different solutions and ideas cheaply. Ultimately, there is no doubt that this project has been a rewarding experience for all of us.