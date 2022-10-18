Some entries for various things accept Equation values. This will go over what can be done with equations.

***

Equations are strings that will be parsed into numbers. Currently, equations support a variety of math functions:
- sqrt()
- sin()
- cos()
- tan()
- floor()
- ceil()
- round()
- print(): Sends an actionbar message with whatever value is in the parenthesis, and returns the value too
- printnv(): Sends an actionbar message with whatever value is in the parenthesis, but returns a value of 0
- (a)^(b)
- (a)m(b): Math.min(a, b)
- (a)M(b): Math.max(a, b)

### Variables

Equations also have some variables that can be used:
- #xPos: X position of the player
- #yPos: Y position of the player
- #zPos: Z position of the player
- #tickDelta: Tick delta of the world
- #dayLight: Day light
- #rainGradient: How faded in precipitation is
- #isSubmerged: Checks if the player is submerged in water. Returns 1 if true, and 0 if false.
- #getTotalTime: Gets the total time of the world
- #getDayTime: Gets the time of the day
- #random: Returns a random double from 0 to 1
- #skyAngle: Angle of the sky (Max angle is 360°)

Special variables:

- #isUsing(<item>): Checks if the player is holding right-click with an item. Returns 1 if true, and returns 0 if false.
- #isHolding(<item>): Checks if the player is holding an item. Returns 1 if true, and returns 0 if false.

#isUsing() and #isHolding() must have an item ID in the parenthesis. A namespace can be included (minecraft:), and items from other mods can be used.

Examples for #isUsing() and #isHolding(): 

- #isUsing(minecraft:spyglass)
- #isUsing(stick)
- #isUsing(botania:tiny_potato)
- #isHolding(minecraft:air)
- #isHolding(diamond_sword)

Some equations can also have unique variables for their own cases.