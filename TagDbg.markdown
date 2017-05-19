<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag dbg](#tag-dbg)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag dbg
| attribute | role | description |
| --------- | ---- | ----------- |
| `print` | required | value to print to the console|

### description
The specified value is written to standard output.

### examples

Print the current value of the `count` variable.

```xml
<dbg print="'value of count: %d'%count" />
```