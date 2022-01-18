The Grid component can be used to display items in a rectangular format.  The placement of items in the grid is determined by the [Item placement](#Item-placement) property. Items to be displayed are selected from the [content](Content) based on the [Tags](#Tags) and [Match](#Match) properties. 

## Item placement

The item placement property allows you to specify where items are placed in the grid. 

- `fill`: simply places items left to right, top to bottom. 
- `use row and column from content` looks at [fields](Content#fields) named `row`, `column`, and optionally `page` to place the items.
In this mode, items without valid `row` and `column` values are skipped. If multiple items specify the same `row` and `column` the first one (after selection by the [tags](#Tags)) wins.

## Tags

The grid can specify one or more tags to use for selecting items from the [content](Content). A tag can be a constant like `Task` or it can be a [state variable](State) like `$group`. By changing the value of the state variables you can control which rows from your content are displayed in the grid. If a tag from the content is a single asterisk, it will match anything.

## Match

The Match property specifies how the tags specified above are compared to the tags from your content. 

- If it is set to `includes` any row that includes all the tags in any order will be selected. 
- If it is set to `sequence` the tags must match those from the content in order.