Vertex lists allow you to customize the shape and UV mappings of an object's vertex.

***

Vertex lists are JSON lists, and the entries of the list must be strings. Below shows how to format an entry in the list:

`x, y, z : uv_x, uv_z`

- x: The X position of the vertex.
- y: The Y position of the vertex.
- z: The Z position of the vertex.
- uv_x: The X position of the UV.
- uv_z: The Z position of the UV.

All values support [equation](https://github.com/fishcute/Celestial/wiki/Equations) parsing.