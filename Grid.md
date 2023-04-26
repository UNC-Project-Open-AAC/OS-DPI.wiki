# Grid

The most common arrangement in AAC, the Grid component will organize data into rows and columns. In order for the Grid to know how to arrange the data, you will need to add Filters specifying which column to pull from in your spreadsheet. To add a Filter, select Add --> Filter from the top menu bar. Then, select from the dropdown menu to specify the Field (denoted with a # and then column name).  

<img width="608" alt="Screenshot 2023-04-25 at 8 31 45 PM" src="https://user-images.githubusercontent.com/113473933/234436622-9b606597-59b1-4bb8-8e86-2d64b3842b4a.png">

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
