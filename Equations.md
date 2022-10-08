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

Equations also have some variables that can be used:
- #xPos: X position of the player
- #yPos: Y position of the player
- #zPos: Z position of the player
- #tickDelta: Tick delta of the world
- #dayLight: Day light
- #rainGradient: How faded in precipitation is
- #isUsingSpyglass: Checks if the player is using a spyglass
- #isSubmerged: Checks if the player is submerged in water
- #getTotalTime: Gets the total time of the world
- #random: Returns a random double from 0 to 1
- #skyAngle: Angle of the sky (Max angle is 360°)

Some equations can also have unique variables for their own cases.