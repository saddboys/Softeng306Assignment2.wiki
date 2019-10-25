# Features

## Design Features
_A  player  life/health  system  where lives/health  can  be  lost/gained/maxed out -_ This was implemented using the resource based system of our game. When the user reaches dangerously low levels they are informed of failing the game. They would have a chance to regain their "life" back every turn or by building the appropriate buildings to do so.

_Monetisation -discuss in your report how your game/code design allows it to be modified to allow for multiple ways for the game to be monetised -_ There are multiple ways that our game could be modified to allow for monetisation. A simple way is to deploy it onto a game store i.e Steam. We would sell it for roughly $5. To do this, we would have to sign the legal documents, pay for the product submission fee and wait during waiting period. Unity provides full support for the publishing onto Steam.

Another method for monetisation is to allow for in-app purchases. We could allow for certain buildings to be built behind a paywall. However, this would mean that the buildings would have to provide a lot of benefits to incentivise the user to purchase these buildings. 

_Major UI redesign (e.g. customizable themes and/or all originally designed art/graphics/sounds -_ Most of the sprites/visuals apparent in the game are custom made. 

_Adding sound/music to the game and triggering on appropriate events -_ All sounds were produced by Ernest. There are three instances of sound: the environment music, the event sound effects and the clicking sounds. 

_Implement a 2.5D or 3D version of the game -_  The game was made with a 2.5D aesthetic. 

## Advanced Features
_Random Level Generation_ - Whenever the player plays a new instance of the game, the map is created using both mathematical functions and randomly generated numbers. The main places where randomness is used are deciding the anchor points of the biomes and deciding "_dimensions of biomes_" (ie. if a dimension is calculated to be _d_ then the final value of _d_ will be _d + delta_ where _delta_ is a random nonce to give all calculated dimensions a bit more variance and randomness). More specifically, the "_dimensions of biomes_" includes it's boundary (how large the biome can get) and it's separation distance (how far apart the biome should be from other biomes). The calculations of all dimensions are done so in terms of the map size so that the biomes created will have dimensions proportional to the map size.

The map features 2 different types of biomes (implemented with different algorithms): area biomes (which can be nested) and river biomes. Each biome type uses a different algorithm to produce different tile generation for that biome. 

Area biomes uses a formula of a circle (just the right top quarter of the circle) to decide whether the tile should be a certain biome. The absolute distance from the tile to the anchor is calculated and this is used to calculate the probability threshold for that given tile. Then a random number is generated for that tile and if that random number is within the probability thresh hold, then the tile is generated as a part of the biome. Due to the formula used, tiles close to the anchor has a high chance of spawning while the probability of spawning quickly drops off as the distance increases. This gives a natural circular biome with high concentration near the anchor that rapidly dies off as tiles get further from the anchor point. 

For river biomes, we wanted it to be near the starting village in the middle of the map (but not interfering the village) so a radius was calculated (once again using the map size and a random nonce) and this was used to create a circle around the village. Then a random point on the circle was established as the anchor point for the river. The gradient of the river was then calculated (the river gradient is tangential to the circle around the village) with another random nonce affecting the gradient to add variance in the river layout. Finally, after every so iteration of extending the river biome the gradient of the river was affected slightly (more than usual) by another random number. The same random number is then used again after the same number of iterations to reverse the gradient to give the river a sinusoidal behaviour.
