Celestial Objects can be registered in [`sky.json`](https://github.com/fishcute/Celestial/wiki/JSON-Files#skyjson)

***

Registered celestial objects must be located in `assets\celestial\sky\(DIMENSION_ID)\objects`, otherwise they will not be loaded.

Celestial objects are things that are rendered in the sky. The vanilla sun and moon are examples of celestial objects.

### Entries:
- `texture`, _String_: The file path to the texture of the object.
- `display`, _JSON Object_: Details for display.
- `rotation`, _JSON Object_: Controls the rotation of the object. [[More details]](https://github.com/fishcute/Celestial/wiki/Rotation)
- `properties`, _JSON Object_: Object properties.
- `populate`, _JSON Object_: Controls the populate feature for the object.

***

## Display

### Entries:
- `scale`, _Equation_: Scale of the object.
- `pos_x`, _Equation_: Added position X of the object.
- `pos_y`, _Equation_: Added position Y of the object.
- `pos_z`, _Equation_: Added position Z of the object.

