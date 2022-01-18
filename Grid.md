The Grid component can be used to display items in a rectangular format.  The placement of items in the grid is determined by the [Item placement](#Item-placement) property. Items to be displayed are selected from the [content](Content) based on the [Tags](#tags) and [Match](#match) properties. 

## Item placement

The item placement property allows you to specify where items are placed in the grid. 

- `fill`: simply places items left to right, top to bottom. The size of the grid is determined by the `Rows` and `Columns` properties.
- `use row and column from content` looks at [fields](Content#fields) named `row`, `column`, and optionally `page` to place the items.
In this mode, items without valid `row` and `column` values are skipped. If multiple items specify the same `row` and `column` the first one (after selection by the tags) wins. The size of the grid is determined by the range of values from the content.

## Rows

The number of rows in the grid when **Item placement** is `fill`.

## Columns

The number of columns in the grid when **Item placement** is `use rows and columns from content`.

## Tags

The grid can specify one or more tags to use for selecting items from the [content](Content). A tag can be a constant like `Task` or it can be a [state variable](State) like `$group`. By changing the value of the state variables you can control which rows from your content are displayed in the grid. If a tag from the content is a single asterisk, it will match anything.

## Match

The Match property specifies how the tags specified above are compared to the tags from your content.

- If it is set to `includes` any row that includes all the tags in any order will be selected. 
- If it is set to `sequence` the tags must match those from the content in order.

## Name

The name of the grid. This property is used in [actions](Actions) to specify the source of an event.

## Scale

The size of the grid relative to other components in the same [stack](Stack).

## Background color

The [color](Color) of the background of buttons in the grid.
