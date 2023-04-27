# Grid

A grid is the most common arrangement in AAC. In the OS-DPI, the Grid component organizes data into rows and columns. In order for the Grid to know how to arrange the data, you will need to add Filters specifying which column to pull from in your spreadsheet. To add a Filter, select **Add** --> **Filter** from the top menu bar. Then, select from the dropdown menu to specify the Field (denoted with a # and then column name).  

Grids can look like [this](https://unc-project-open-aac.github.io/OS-DPI/#Core_with_MP4s_Sophie), or [this](https://unc-project-open-aac.github.io/OS-DPI/#e_tranv3), or this. 



## Properties

### Fill Items
Boolean

### Rows
Integer

### Columns
Integer

### Scale
The size of the Grid relative to the other components in the
same [stack](Stack).

### Name
The name of the Grid. This property is used in
[actions](Actions) to specify the [origin](Acions#Origin) of an event.

### Background
The [color](Color) of the background in the Grid.

## Components you may add

- [Filter](GridFilter)
