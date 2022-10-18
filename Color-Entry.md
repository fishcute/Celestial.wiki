Color entries allow for more customization for colors of objects.

***

Color entries can be formatted in two ways:

`(name): "#ffffff"`

`(name): {}`

The first method of formatting color entries allows you to set a simple color that won't be changed in any way. This method can be better for performance.

The second method allows for changing colors and more complicated things.

## Complex Color Entries

Complex color entries allow you to set a base color, and other colors with an alpha value that will be mixed with the base color.

### Entries:

- `base_color`, _String/HEX Color_: The base color that other colors will be added onto.
- `colors`, _JSON Object list_: The list of other colors that will be added onto the base color.
- `update_frequency`, _Integer_: How often the color will be updated (Higher values will make the color update less frequently, but performance will improve).

