The environment details section in [`sky.json`](https://github.com/fishcute/Celestial/wiki/JSON-Files#skyjson) allows resource packs to change environmental details, such as fog, sky colors, and other various things.

***

### Entries:
- `fog_color`, _String_: The hex color of fog.
- `sky_color`, _String_: The hex color of the sky.
- `twilight_color`, _String_: The hex color of sunrises/sunsets.
- `twilight_alpha`, _Equation_: The alpha value of sunrises/sunsets.
- `sky_darkness`, _Equation_: How much darkness should be added to the sky/fog color.
- `clouds`, _JSON Object_: Details for cloud rendering. [[More details]](https://github.com/fishcute/Celestial/wiki/Environment-Details#cloud-details)
- `fog`, _JSON Object_: Details for fog rendering. [[More details]](https://github.com/fishcute/Celestial/wiki/Environment-Details#fog-details)

***

## Cloud Details

### Entries:
- `height`, _Integer_: The y-level of clouds.
- `color`, _String_: The hex color of clouds.

***

## Fog Details

### Entries:
- `has_thick_fog`, _Boolean_: Use nether fog.
- `fog_start`, _Equation_: The start distance of fog. Will not have an affect if `has_thick_fog` is enabled.
- `fog_end`, _Equation_: The end distance of fog. Will not have an affect if `has_thick_fog` is enabled.

Variables for `fog_start` and `fog_end`:
- #viewDistance: Render distance
- #minViewDistance: Math.min(viewDistance, 192.0). This is probably not very useful, so it will most likely get removed in the future, as it can be replicated using current equation functions.