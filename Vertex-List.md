# Note: The format of vertex lists will get changed in a future update.

Vertex lists allow you to customize the shape and UV mappings of an object's vertex.

***

Vertex lists are JSON lists, and the entries of the list must be strings. Below shows how to format an entry in the list:

`x, y, z : uv_x, uv_z`

- x: The X position of the vertex.
- y: The Y position of the vertex.
- z: The Z position of the vertex.
- (Optional) uv_x: The X position of the UV.
- (Optional) uv_z: The Z position of the UV.

If an object is using `solid_color`, uv_x, and uv_z cannot be present.
All values support [equation](https://github.com/fishcute/Celestial/wiki/Equations) parsing.

***

### Examples

Renders a square with a texture.

```
"vertex": [
	"10, 50, -10 : 0, 0",
	"10, 50, 10 : 0, 1",
	"-10, 50, 10 : 1, 1",
	"-10, 50, -10 : 1, 0"
]
```

Renders a right triangle with a texture.

```
"vertex": [
	"10, 10, -10 : 0, 0",
	"10, 10, 10 : 0, 1",
	"-10, 10, 10 : 1, 1",
	"0, 0, 0 : 1, 0"
]
```

Renders a square without a texture.

```
"vertex": [
	"10, 50, -10",
	"10, 50, 10",
	"-10, 50, 10",
	"-10, 50, -10"
]
```
