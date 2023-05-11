# Grid

A grid is the most common arrangement in AAC. As expected, the OS-DPI Grid component organizes data into rows and columns. In order for the Grid to know how to arrange the data, you will need to add Filters specifying which column to pull from in your spreadsheet. To add a Filter, select **Add** --> **Filter** from the top menu bar. Then, select from the dropdown menu to specify the Field (denoted with a # and then column name).  

Grids can look like [this](https://unc-project-open-aac.github.io/OS-DPI/#Core_with_MP4s_Sophie) 6x6 grid with text and an icon or [this](https://unc-project-open-aac.github.io/OS-DPI/#e_tranv3) 4-quadrant keyboard. The goal of the OS-DPI is to allow simulation of any UI the designer intends to create. 



## Properties

### Fill Items
Boolean

### Rows
Integer

### Columns
Integer

### Scale
The size of the Grid relative to the other components in the
same [[stack]].

### Name
The name of the Grid. This property is used in
[[actions]] to specify the [origin](Acions#Origin) of an event.

### Background
The [[color]] of the background in the Grid.

## Components you may add

- [[Filter]]

## Backlinks
* [[Stack]]
	* [[Grid]]
* [[Tab Panel]]
	* [[Grid]]
* [[Page]]
	* [[Grid]]
* [[Layout]]
	* To build out a Layout, consider which components you would like to see visually represented. If you want a grid design, you will may need to add a [[Grid]], [[Stack]], and [[Display]] to the already existing [[Page]].
	* [[Grid]]
* [[Terminology]]
	* **[[Grid]]** - any combination of rows and columns that can be filled with text, images, etc.
