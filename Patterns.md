# Patterns

[Patterns Tutorial] (https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Patterns-Tutorial)

The Patterns panel allows creating patterns of access, commonly referred to as _scanning_. Within the Patterns panel, the designer can decide what pattern and arrangement of access will occur across the display. The Project Open team has allowed research with participants to inform Pattern decisions. For example, one participant demonstrated the need for a unique scanning pattern to cycle through a grid design row by row x2 and then to the control icons of the display (i.e., the Clear button to clear the display window). The OS-DPI is built to simulate any conceivable scanning Pattern that the designer intends to create.

<img width="654" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/bdabb044-6384-4ee6-88bb-922fc4440de2">

<br>

Default Patterns in a new design include:
* None
* Controls and rows
* Fill page order

<img width="616" alt="Screenshot 2023-05-31 at 3 28 23 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/cf0e2cbe-3140-49ba-b46b-283e3a00168c">

The currently active Pattern will have a blue dot. In the screenshot above, Controls and rows is active.

## How to Implement Patterns

First, you will need to decide what pattern of scanning you are intending to simulate.

### _Want the display to scan row by row?_

1. Click on **Row Column** (you can rename this anything you'd like in the Name box)
2. Check the **Active** box
3. In **Cycles**, enter the number of times you'd like the scanning to cycle through the pattern before stopping.
4. Use the **Cue** dropdown box to select which visual cue will be used to make the user aware that scanning is occurring. 
5. In Selector, you to choose buttons to be included in the scan, determined by **Fields** in your spreadsheet.  Be sure to select #row so that the OS-DPI selects by rows for the scanning pattern.  

_**The Project Open team has an example of a single word grid design that uses row by row scanning [here](https://github.com/UNC-Project-Open-AAC/OS-DPI/blob/main/README.md#demonstrations). Take a look!**_

***

### _Want the display to scan column by column?_

1. Click on **Column Row**
2. Check the **Active** box
3. In **Cycles**, enter the number of times you'd like the scanning to cycle through the pattern before stopping.
4. Use the **Cue** dropdown box to select which visual cue will be used to make the user aware that scanning is occurring. 
5. In **Selector**, you to choose buttons to be included in the scan, determined by **Fields** in your spreadsheet. Be sure to select #column so that the OS-DPI selects by rows for the scanning pattern.  

***

### _Want the display to scan in a new pattern?_

**Row Column**, **Column Row**, and **Controls and Rows** are the OS-DPI default scanning patterns. These default patterns are named for the Fields that are defined within the spreadsheet. You can create any unique scanning pattern by simply defining the **Field** from your spreadsheet in the Group By box.

<img width="883" alt="Screenshot 2023-06-06 at 5 02 00 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/67836cd4-9e4e-4fdb-8b44-3b34b3577773">

## Properties

### Cycles
Number of times to repeat the scan before popping up one level. 
> Example: Fill in "2" if you want the cycling to occur twice before stopping.

### Cue
The Cue to use to indicate the currently selected button or group. 

### Name
The name of the Pattern.

### Active
A checkbox indicating if this is the currently active Pattern.

## Components you may add

- [Selector](#Selector)
- [Group](#Group)

# Selector
A selector allows you to choose buttons to be included in the scan. Adjacent
selectors are catenated allowing you to produce patterns that scan through some
buttons and then continue with others.

## Components you may add

- [Filter](#Filter): Include a subset of the buttons.
- [Group By](#Group-By): Group them by the value of a Field.
- [Order By](#Order-By): Order them by the value of a Field.

# Group
A group allows you to create a hierarchical scan pattern made from
[Selector](#Selector)s or other [Group](#Group)s.

## Properties

### Name
The name of the group. This may be used by Audio Cues.

### Cycles
Number of times to repeat the contained elements before popping up one level.

### Cue
The Cue to use to indicate the currently selected button or group.

### Components you may add

- [Selector](#Selector)
- [Group](#Group)

# Filter

A Filter allows you to select a subset of the buttons based on the values of the
Fields from the Content associated with the buttons.

Enter an expression using a Field name such as `#row`. For example `#row = 1`
would select buttons on the first row.

# Group By

Group buttons by the value of a Field. This component will automatically create
named groups from the buttons that are selected.

## Properties

### Name
The name of the group. Field names in this string will be replaced by
their value.

### Cue
The Cue to use for this Group.

### Cycles
The number of times to repeat the scan through the group.

# Order By

Order buttons by the value of a Field.

## Backlinks
* [[Terminology]]
	* **[[Patterns]]** - primarily intended for switch access. Think, how scanning patterns will occur. 
