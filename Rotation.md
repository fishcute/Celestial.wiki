All `rotation` entries have a common format. This will go over that format.

### Entries:
- `degrees_x`, _Equation_: The X degrees of the rotation.
- `degrees_y`, _Equation_: The Y degrees of the rotation.
- `degrees_z`, _Equation_: The Z degrees of the rotation.
- `base_degrees_x`, _Equation_: The base X degrees of the rotation.
- `base_degrees_y`, _Equation_: The base Y degrees of the rotation.
- `base_degrees_z`, _Equation_: The base Z degrees of the rotation.


Variables for `degrees_x`, `degrees_y`, `degrees_z`, `base_degrees_x`, `base_degrees_y`, and `base_degrees_z`:
- #skyAngle: Angle of the sky out of 360°

### Base degrees
Base degrees are the # of degrees the object is rotated by, before applying the normal rotations. The base degrees give you more control over rotation, but are not required for simple rotations, such as the sun's rotation. Base degrees can also be more confusing to understand.

