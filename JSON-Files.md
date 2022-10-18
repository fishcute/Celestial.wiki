All the JSON files that are used.

***

## dimensions.json

This is the file that will allow you to register skies for specific dimensions.

***

`dimensions.json` will only function if the file is located at ``assets\celestial\sky``.

### Entries:
- `dimensions`, _String list_: The list of all dimensions to be loaded.

## variables.json

This is the file where [custom variables](https://github.com/fishcute/Celestial/wiki/Custom-Variables) can be registered.

***

`variables.json` will only function if the file is located at ``assets\celestial\sky``.

### Entries:
- `variables`, _JSON Object list_: The list of all custom variables to be registered.

## sky.json

This is the file that will allow you to register skies for specific dimensions.

***

`sky.json` will only function if the file is located at ``assets\celestial\sky\(DIMENSION_ID)``.

### Entries:
- `sky_objects`, _String list_: The list of file names for all [celestial object](https://github.com/fishcute/Celestial/wiki/Celestial-Object-Entry) to be rendered. File names should not include ".json".
- `render_type`, _String_: The way the sky will be rendered. [[More details]](https://github.com/fishcute/Celestial/wiki/Sky-Render-Type#render-types)
- `skybox_texture`, _String_: The file path for the texture of the skybox, if using skybox sky rendering. [[More details]](https://github.com/fishcute/Celestial/wiki/Sky-Render-Type#skybox)
- `environment`, _JSON Object_: Details for environment rendering. [[More details]](https://github.com/fishcute/Celestial/wiki/Environment-Details#fog-details)