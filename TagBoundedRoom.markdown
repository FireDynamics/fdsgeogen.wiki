<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag bounded_room](#tag-bounded_room)
    - [resulting variables](#resulting-variables)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag bounded_room

| attribute | role | description |
| --------- | ---- | ----------- |
| `x1, x2, y1, y2, z1, z2` | implicit | the minimal spacial extension of the interior of the room |
| `bx1, bx2, by1, by2, bz1, bz2` |  optional | default 0: thickness of the walls in relation to `wt` |
| `wt` | optional | default 0.0: reference value for wall thickness |
| `ax, ay, az` | optional | default 1: if the domain needs to be extended due to incompatible mesh spacing and spacial extensions, this attribute sets wheather the minimal direction (0) or the maximal direction (1) shall be extended |
| `delta` | implicit | the mesh spacing |
| `wall_color` | optional | default `FIREBRICK`: color of room walls |
| `wall_transparency` | optional | default 0.5: transparency of walls |
| `P` | optional | number of meshes to split into |

### resulting variables

| variables | description |
| --------- | ----------- |
| `xmin, xmax, ymin, ymax, zmin, zmax` |  the resulting physical extension of the mesh, taking into account incompatibilities of prescribed extension and grid spacing, as well as enclosing walls |
| `nx, ny, nz` | resulting number of grid cells in each direction|

### description

This tag computes the values needed to generate a given room extension and grid spacing and creates said room including the mesh. The walls surrounding the room are only generated when they are specified. A wall thickness of 0 would result in no walls generated.

The purpose of this tag is to make creating a generic room possible with a single tag and therefore easier and less prone to errors.

### examples

The following example creates a mesh with the physical extensions of [0.0, 2.4] x [0.0, 2.4] x [0.0, 2.5] with a grid spacing of 0.1; the resulting numbers of grid points (`nx, ny, nz`) and -- if needed, due to restrictions on the number of grid points per direction -- the new extension (`xmin, xmax, ymin, ymax, zmin, zmax`). Note the implicit passing of the `delta` variable to `bounded_room`.

```xml
<var delta = '0.1' />
<var room_x='2.4' room_y='2.4' room_z='2.5' />

<bounded_room x1='0.0' x2='room_x + 1.0' y1='0.0' y2='room_y' z1='0.0' z2='room_z + 1.0' />
```