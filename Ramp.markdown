<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Ramps](#ramps)
    - [Single ramp statements](#single-ramp-statements)
    - [Ramps from file](#ramps-from-file)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Ramps
Ramps can be defined with FDSgeogen in several ways.

## Single ramp statements 

Using the FDS syntax to create a single RAMP statement for a single point in time:
```xml
<fds>
        <fds_ramp id="'FDS_keyword'" t="20.0" f="0.45" />
        <fds_ramp id="'FDS_keyword'" t="377.0" f="0.6" />
        <fds_ramp id="'FDS_keyword'" t="677.0" f="0.85" />
</fds>
```

The above example produces the following FDS input file (excerpt only):

```fortran
&RAMP ID='FDS_keyword', T=20.000000, F=0.450000/ 
&RAMP ID='FDS_keyword', T=377.000000, F=0.600000/ 
&RAMP ID='FDS_keyword', T=677.000000, F=0.850000/ 
```

## Ramps from file
Using the [ramp tag](TagRamp) to create multiple RAMP statements from a passed file works as follows.

Every line of the file contains one set of values used to create one RAMP statement. The values are comma-seperated. Only the first two values will be interpreted, other values will be ignored.

```xml
<fds>
        <ramp id="'fromfile'" file="test_ramp.txt" /> 
</fds>
```

with the content of `test_ramp.txt` being

```csv
20.0,    0.45,  This 
377.0,   0.6,   will be
677.0,   0.85,  ignored.
```

It produces the following FDS input file (excerpt only):

```fortran
&RAMP ID='fromfile' T=20.000000, F=0.450000 / 
&RAMP ID='fromfile' T=377.000000, F=0.600000 / 
&RAMP ID='fromfile' T=677.000000, F=0.850000 /
```
