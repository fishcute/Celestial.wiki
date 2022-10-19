![test](https://i.imgur.com/R67eF8R.png)

A Minecraft mod for Fabric and Forge that allows you to customize the sky.

If you find anything missing or incorrect, please create an issue or ping me on the discord.

***

This will go over how to create your own resource pack for Celestial.

[Creating the `dimension.json`](https://github.com/fishcute/Celestial/wiki/JSON-Files#dimensionsjson)

[Adding dimension entries](https://github.com/fishcute/Celestial/wiki/Dimension-Entry)

[Creating the `sky.json` for a dimension](https://github.com/fishcute/Celestial/wiki/JSON-Files#skyjson)

[Changing environment details](https://github.com/fishcute/Celestial/wiki/Environment-Details)

[Adding a celestial object](https://github.com/fishcute/Celestial/wiki/Celestial-Object-Entry)

[Adding custom variables](https://github.com/fishcute/Celestial/wiki/Custom-Variables)

***

## Entry types:

When looking at this wiki, you might see a list of entries. Entry types are the italicized text in the list entries.

This will go over what each entry type is.

- String: A character, or text.
- Integer: A number without a decimal point.
- Double: A number with a decimal point.
- String list: A list of strings/text.
- JSON Object: A json element. There will usually be an explanation available as to how the JSON object should be formatted.
- JSON Object List: A list of JSON objects. There will usually be an explanation available as to how the list should be formatted.
- Equation: Can be entered as a double or a string. If entered as a string, it will be solved as a math equation. [[More Details]](https://github.com/fishcute/Celestial/wiki/Equations)
- Color Entry: Can be entered as a string, or a JSON object. If entered as a string, value must be a HEX color code. [[More Details]](https://github.com/fishcute/Celestial/wiki/Color-Entry)
- File Path: The path to a texture file. Should include a namespace at the start. (Example: `minecraft:textures/block/stone.png`) 

***

## Outdated Wiki Pages:

[Changing star details (1.0.1-)](https://github.com/fishcute/Celestial/wiki/%5BRemoved%5D-Star-Details)

Why this was removed: In versions above 1.0.1, stars can be created using [celestial objects](https://github.com/fishcute/Celestial/wiki/Celestial-Object-Entry).

[Sky render types (1.2-)](https://github.com/fishcute/Celestial/wiki/%5BRemoved%5D-Sky-Render-Type)

Why this was removed: In versions above 1.2, [skybox objects](https://github.com/fishcute/Celestial/wiki/Skybox-Objects) can now be created.

***

Download the template resource pack [here](https://github.com/fishcute/Celestial/raw/forgefabric-1.2-1.19/TemplateResourcePack1.2.zip)

The template resource pack includes all vanilla features, and allows for them to be customized or removed.

Confused, or don't know what to do? [Check out the demo packs](https://www.curseforge.com/minecraft/texture-packs/celestial-demo-packs)

If you need assistance, or have a question about something, feel free to [ask on the discord](https://discord.gg/9KsHkDE6u2).