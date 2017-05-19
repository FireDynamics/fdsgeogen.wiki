<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag dump](#tag-dump)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag dump

| attribute | role | description |
| --------- | ---- | ----------- |
| `text` | optional | text to be written **unprocessed** to the FDS input file, i.e. it needs / must not be a python type and therefore no additional `'` are needed |
| `str` | optional | expression / value to be interpreted and written to the FDS input file |
| `file` | optional | file whose content is to be written **unprocessed** to the FDS input file |

### description
A string or the content of file passed as node arguments, either processed or unprocessed, are written to the FDS input file. The written content is not changed.

### examples
Print variable value to the FDS input file, just for documentation or further usage:

```xml
<var a="5.6" />
<dump str="'!! value of a : %f'%a" />
```