<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag info](#tag-info)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag info

| attribute | role | description |
| --------- | ---- | ----------- |
| `chid` | required | job identifier |
| `title` | optional | title of the FDS job file |
| `outfile` | required | filename of the resulting FDS input file |
| `subdir` | optional | name of subdirectory to be created, default: `./` |

### description 

A new FDS input file is generated and the `HEAD` section is set. A short info about the job is written to standard output.

### examples

This node will create subdirectories and fds input files that use the variable `para_id` as counter in the template `id_XXX` and `basic_para_idXXX.fds`. Therefore the created files in this example are `id_XXX/basic_para_idXXX.fds`. All `XXX` are replaced by the current value of `para_id`.

```xml
<info chid="'basic_para'" subdir="'id_%03d'%para_id" outfile="'basic_para_id%03d.fds'%para_id"/>
```