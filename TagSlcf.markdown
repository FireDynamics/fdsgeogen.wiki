<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag slcf](#tag-slcf)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag slcf
| attribute | role | description |
| --------- | ---- | ----------- |
| `q` | required | quantity of slices |
| `v` | optional | determines that a vector is used |
| `x, y, z` | optional | position at chosen dimension of the slice |

### description

The settings for recording slice files are set with the given properties.

### examples

The following node creates four slices: two for the quantity `TEMPERATURE` at the x-position `fx` and at y-position `fy`, at the same two positions the other quantity `VELOCITY` gets captured by a slice.

```xml
<slcf q="’TEMPERATURE ’, ’VELOCITY ’" x="fx" y="fy" />
```