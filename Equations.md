Some entries for various things accept Equation values. This will go over what can be done with equations.

***

Equations are strings that will be parsed into numbers. 

## Functions

Currently, equations support a variety of math functions:
- sqrt(): Returns the square root of a number.
- sin(): Sine
- cos(): Cosine
- tan(): Tangent
- floor(): Rounds down a number to the closest integer.
- ceil(): Rounds up a number to the closest integer.
- round(): Rounds a number to the closest integer.
- abs(): Returns the absolute value of a number.
- radians(): Returns an angle converted to radians.
- arcsin(): Arcsine
- arccos(): Arccosine
- arctan(): Arctangent
- print(): Sends an actionbar message with whatever value is in the parenthesis, and returns the value too.
- printnv(): Sends an actionbar message with whatever value is in the parenthesis, but returns a value of 0.
- (a)^(b): Returns (a) to the power of (b).
- (a)m(b): Returns the smallest number.
- (a)M(b): Returns the largest number.
- (a)&(b): Returns 1 if a and b are equal to 1. Returns 0 if not.
- (a)|(b): Returns 1 if a or b are equal to 1. Returns 0 if not.
- (a)=(b): Returns 1 if a and b are equal to each other. Returns 0 if not.
- (a)>(b): Returns 1 if a is greater than b. Returns 0 if not.
- (a)<(b): Returns 1 if a is less than b. Returns 0 if not.

## Variables

Equations also have some variables that can be used:
- #xPos: X position of the player
- #yPos: Y position of the player
- #zPos: Z position of the player
- #tickDelta: Gets the tick delta of the world.
- #dayLight: Gets the day light of the world.
- #rainGradient: How faded in precipitation is.
- #isSubmerged: Checks if the player is submerged in water. Returns 1 if true, and 0 if false.
- #getTotalTime: Gets the total time of the world.
- #getDayTime: Gets the time of the day.
- #random: Returns a random double from 0 to 1.
- #skyAngle: Angle of the sky (Max angle is 360°).
- #maxInteger: Returns the maximum integer possible.
- #yaw: Yaw of the player's head (-180° to 180°).
- #pitch: Pitch of the player's head (-180° to 180°).
- #isLeftClicking: Returns 1 if the player is holding left-click. Returns 0 if not.
- #isRightClicking: Returns 1 if the player is holding right-click. Returns 0 if not.
- #pi: Returns the value of pi.
- #moonPhase: Returns the phase of the moon.

Some equations can also have unique variables for their own cases.

## Special variables:
Unlike normal variables, special variables accept arguments that will determine the value of the variable.
***

### #isUsing(item)

Checks if the player is holding right-click with an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parenthesis. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:
- #isUsing(minecraft:spyglass)
- #isUsing(stick)
- #isUsing(botania:tiny_potato)

***

### #isHolding(item): 

Checks if the player is holding an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parenthesis. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:

- #isHolding(minecraft:air)
- #isHolding(diamond_sword)

***

### #isMiningWith(item): 

Checks if the player is holding left-click with an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parenthesis. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:

- #isMiningWith(diamond_pickaxe)
- #isMiningWith(mekanism:atomic_disassembler)

***

### #distanceTo(x, y, z): 

Returns the distance (in blocks) to a point of coordinates.

This variable must have three numbers in the parenthesis.

Examples:

- #distanceTo(0, 0, 0)
- #distanceTo(1000.0, 126, 15.5)

***

### #isInArea(x1, y1, z1, x2, y2, z2): 

Returns if the player is inside of a cube area. Returns 1 if true, and returns 0 if false.

This variable must have six numbers in the parenthesis.

Examples:

- #isInArea(-1, -1, -1, 1, 1, 1)
- #isInArea(-500, -64, -500, 500, 319, 500)

***

### #distanceToArea(x1, y1, z1, x2, y2, z2): 

Returns the distance (in blocks) a player is to a cube area.

This variable must have six numbers in the parenthesis.

Examples:

- #distanceToArea(-500, -1, -500, 0, 1, 0)
- #distanceToArea(-2.5, -2.5, -2.5, 2.5, 2.5, 2.5)