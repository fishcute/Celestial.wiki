All the JSON files that are used.

## dimensions.json

This is the file that will allow you to register skies for specific dimensions.

***

`dimensions.json` will only function if the file is located at ``assets\celestial\sky``.

### Entries:
- `dimensions`, _String list_: The list of all dimensions to be loaded.

## sky.json

This is the file that will allow you to register skies for specific dimensions.

***

`sky.json` will only function if the file is located at ``assets\celestial\sky\(DIMENSION_ID)``.

### Entries:
- `sky_objects`, _String list_: The list of all celestial objects to be rendered.
- `render_type`, _String_: The way the sky will be rendered.
- `skybox_texture, _String_`: The file path for the texture of the skybox, if using skybox sky rendering.
- `environment`, _JSON Object_: Details for environment rendering.
- `stars`, _JSON Object_: Details for star rendering.