<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [tag section](#tag-section)
    - [description](#description)
    - [examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## tag section

### description

This tag has the purpose to help structuring the FDS-XML input file. It has no functionality and will be ignored when the file is evaluated. Nodes in a section will be evaluated normally.

### examples
```xml
<fds>
    <section id="Example">
        <!-- this is a section -->
    </section>
    <section id="Example2">
        <!-- this is another section -->
    </section>
</fds>
```