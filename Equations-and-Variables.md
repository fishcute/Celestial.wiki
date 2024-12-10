Some entries for various things accept Equation values. This will go over what can be done with equations.

***

Equations are strings that will be parsed into numbers. Equations can also be parsed as doubles.

Some examples of equations:

`"scale": "posY / 4"`

`"alpha": "rightClickingWith('minecraft:spyglass') | rightClickingWith('minecraft:glass)'"` 

`"distance": "print(10 * dayLight)"`

`"pos_x": 5`

Equations must be written as strings to use functions, variables, and mathematical expressions

## Functions

Currently, equations support a variety of math functions:
- sqrt(x): Returns the square root of a number.
- sin(x): Sine (Value is converted to radians)
- cos(x): Cosine (Value is converted to radians)
- tan(x): Tangent (Value is converted to radians)
- floor(x): Rounds down a number to the closest integer.
- ceil(x): Rounds up a number to the closest integer.
- round(x): Rounds a number to the closest integer.
- abs(x): Returns the absolute value of a number.
- radians(x): Returns an angle converted to radians.
- arcsin(x): Arcsine (Value is converted to radians)
- arccos(x): Arccosine (Value is converted to radians)
- arctan(x): Arctangent (Value is converted to radians)
- print(x): Sends an actionbar message with whatever value is in the parenthesis, and returns the value too.
- printnv(x): Sends an actionbar message with whatever value is in the parenthesis, but returns a value of 0.
- (a)^(b): Returns (a) to the power of (b).
- (a)&(b): Returns 1 if a and b are equal to 1. Returns 0 if not.
- (a)|(b): Returns 1 if a or b are equal to 1. Returns 0 if not.
- (a)=(b): Returns 1 if a and b are equal to each other. Returns 0 if not.
- (a)>(b): Returns 1 if a is greater than b. Returns 0 if not.
- (a)<(b): Returns 1 if a is less than b. Returns 0 if not.
- min(a, b): Returns the smallest number.
- max(a, b): Returns the largest number.
- clamp(x, min, max): Clamps a number between two values.
- modulo(x, divisor): Returns the remainder of a value divided by a divisor.
- repeat(x, min, max): Wraps a number within a range, and repeats it cyclically when it exceeds the bounds.

## Variables

Equations also have some variables that can be used.

### Player Variables
- posX: X position of the player
- posY: Y position of the player
- posZ: Z position of the player
- headYaw: Yaw of the player's head (-180° to 180°).
- headPitch: Pitch of the player's head (-180° to 180°).
- isLeftClicking: Returns 1 if the player is holding left-click. Returns 0 if not.
- isRightClicking: Returns 1 if the player is holding right-click. Returns 0 if not.
- isSubmerged: Checks if the player is submerged in water. Returns 1 if true, and 0 if false.
- [rightClickingWith(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#rightclickingwithitem): Checks if the player is right-clicking with an item (Does not work with offhand yet). Returns 1 if true, and 0 if false.
- [holding(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#holdingitem): Checks if the player is holding an item (Does not work with offhand yet). Returns 1 if true, and 0 if false.
- [leftClickingWith(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#leftclickingwithitem): Checks if the player is left-clicking with an item (Does not work with offhand yet). Returns 1 if true, and 0 if false.
- [distanceTo(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#distancetox-y-z): Returns the distance from the player to a coordinate.
- [inArea(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#inareax1-y1-z1-x2-y2-z2): Returns 1 if the player is within an area defined by two coordinate points. Returns 0 if not.
- [distanceToArea(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#distancetoareax1-y1-z1-x2-y2-z2). Returns the distance from the player to the edge of an area.

### World Variables
- dayLight: Gets the daylight of the world.
- starAlpha: Gets the brightness of stars.
- rainAlpha: How faded in precipitation is.
- gameTime: Gets the total time of the game instance.
- worldTime: Gets the total time of the world.
- dayTime: Gets the time of the day (0-24000).
- moonPhase: Returns the phase of the moon.
- skyDarken: Returns the sky darken modifier.
- lightningFlashTime: Returns the duration of the lightning flash effect.
- thunderAlpha: How faded in thunder is.
- twilightAlpha: Returns how faded in the twilight effect is.
- skyAngle: Angle of the sky (0-360).
- biomeTemperature: Returns the [temperature](https://minecraft.wiki/w/Biome#Temperature) of the player's current biome.
- biomeDownfall: Returns the [downfall](https://minecraft.wiki/w/Biome#Downfall) of the player's current biome.
- biomeHasSnow: Returns 1 if it can snow in the player's current biome. Returns 0 if not.
- [inBiome(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#inbiomebiome): Returns 1 if the biome at the player's location is equal to the biome provided. Returns 0 if not.
- [distanceToBiome(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#distancetobiomesearchradius-biome) Returns the distance to the nearest provided biome (Within render distance). Does a three-dimensional search.
- [distanceToBiomeFlat(...)](https://github.com/fishcute/Celestial/wiki/Equations-and-Variables#distancetobiomeflatsearchradius-ylevel-biome) Returns the distance to the nearest provided biome (Within render distance). Does a two-dimensional search (Better for performance).

### Math Variables
- maxInteger: Returns the maximum integer possible.
- pi: Returns the value of pi.
- random: Returns a random double from 0 to 1.

### Real World Variables
- localDayOfYear: Returns the local day of the year (Out of 365 days).
- localDayOfMonth: Returns the local day of the month (Out of 28 to 31 days).
- localDayOfWeek: Returns the local day of the week (Out of 7 days).
- localMonth: Returns the local month of the year (Out of 12 months).
- localYear: Returns the local year.
- localSecondOfHour: Returns the local second of the hour (Out of 3600).
- localMinuteOfHour: Returns the local minute of the hour (Out of 60).
- localSecondOfDay: Returns the local second of the day (Out of 86400).
- localMinuteOfDay: Returns the local minute of the day (Out of 1440).
- localHour: Returns the local hour of the day (Out of 24).

### Other Variables
- tickDelta: Gets the tick delta.

Some equations can also have unique variables for their own cases.

## Special variables
Unlike normal variables, special variables accept arguments that will determine the value of the variable.
***

### rightClickingWith('item')

Checks if the player is holding right-click with an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parentheses. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:
- rightClickingWith('minecraft:spyglass')
- rightClickingWith('stick')
- rightClickingWith('botania:tiny_potato')

***

### holding('item'): 

Checks if the player is holding an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parentheses. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:

- holding('minecraft:air')
- holding('diamond_sword')

***

### leftClickingWith('item'): 

Checks if the player is holding left-click with an item. Returns 1 if true, and returns 0 if false.

This variable must have an item ID in the parentheses. A namespace can be included (minecraft:), and items from other mods can be used.

Examples:

- leftClickingWith('diamond_pickaxe')
- leftClickingWith('mekanism:atomic_disassembler')

***

### distanceTo(x, y, z): 

Returns the distance (in blocks) to a point of coordinates.

This variable must have three numbers in the parentheses.

Examples:

- distanceTo(0, 0, 0)
- distanceTo(1000.0, 126, 15.5)

***

### inArea(x1, y1, z1, x2, y2, z2): 

Returns if the player is inside of a cube area. Returns 1 if true, and returns 0 if false.

This variable must have six numbers in the parentheses.

Examples:

- inArea(-1, -1, -1, 1, 1, 1)
- inArea(-500, -64, -500, 500, 319, 500)

***

### distanceToArea(x1, y1, z1, x2, y2, z2): 

Returns the distance (in blocks) a player is to a cube area.

This variable must have six numbers in the parentheses.

Examples:

- distanceToArea(-500, -1, -500, 0, 1, 0)
- distanceToArea(-2.5, -2.5, -2.5, 2.5, 2.5, 2.5)

***

### inBiome('biome'...):

Returns 1 if the player is in the biome provided, and 0 if not.

This variable must have at least one biome name in the parentheses. A namespace can be included, and biomes from other mods can be used.

Examples:

- inBiome('plains')
- inBiome('twilightforest:thornlands')
- inBiome('desert', 'badlands', 'savanna')

*** 
### distanceToBiome(searchRadius, 'biome'...)

Returns how near the player is to a biome (Returns a value from 0 to 1).

This variable must have at least one biome name in the parentheses. A namespace for the biome argument can be included, and biomes from other mods can be used.

searchRadius determines the radius of the check. If this number is set to 3, it will search in a diameter of 6 blocks.

The search will also be done in a three dimensional area, which can makes this function quite memory intensive when searching large areas. For example, if the search radius is 16, it will search in a `32^3` area, or `32*32*32`, which is equal to 32768 blocks. As the search radius increases, this number will also increase.

For search radiuses above 15 blocks, it is **strongly** recommended to use the [#distanceToBiomeIgnoreY](https://github.com/fishcute/Celestial/wiki/Equations#distancetobiomeignoreybiome-optional-searchradius-optional-ylevel) variable.

Examples:
- distanceToBiome(6, 'minecraft:desert')
- distanceToBiome(3, 'byg:frosted_taiga')
- distanceToBiome(5, 'minecraft:snowy_taiga', 'minecraft:taiga')

***
### distanceToBiomeFlat(searchRadius, yLevel, 'biome'...)

Returns how near the player is to a biome (Returns a value from 0 to 1), using a set Y level.

This variable must have at least one biome name in the parentheses. A namespace for the biome argument can be included, and biomes from other mods can be used.

searchRadius determines the radius of the check. If this number is set to 3, it will search in a diameter of 6 blocks.

This variable only does a two dimensional search, but is significantly better for performance when having larger search areas. If the radius is set to 20, the amount of blocks searched will be equal to `40^2`, or `40*40`, which is equal to 1600.

Can effectively search with radiuses up to 110.

Examples:
- distanceToBiomeFlat(10, 70, 'river')
- distanceToBiomeFlat(60, posY, 'minecraft:ocean')
- distanceToBiomeFlat(80, 100, 'minecraft:beach')

