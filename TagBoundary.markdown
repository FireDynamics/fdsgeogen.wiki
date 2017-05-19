<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag boundary](#tag-boundary)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag boundary

| attribute | role | description |
| --------- | ---- | ----------- |
|`x, y, z`          | optional | boundary conditions for the corresponding direction, effecting both surfaces |
|`xmin, ymin, zmin` | optional | boundary condition for the corresponding direction, effecting only the surface closer to the origin |
|`xmax, ymax, zmax` | optional | boundary condition for the corresponding direction, effecting only the surface more distant to the origin |

### description
Open surfaces are assigned as boundary conditions for a direction when the corresponding argument is assigned the value `open`. Assigning other values has no effect.

### examples

The following node creates open boundary conditions for both boundaries in x- and y-direction and at the max-side of the z-direction.

```xml
<boundary x="'open'" y="'open'" zmax="'open'" />
```