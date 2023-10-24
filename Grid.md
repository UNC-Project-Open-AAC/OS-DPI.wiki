# Grid

A grid is the most common arrangement in AAC. As expected, the OS-DPI Grid component organizes data into rows and columns. In order for the Grid to know how to arrange the data, you will need to add Filters specifying which column to pull from in your spreadsheet. To add a Filter, select **Add** --> **Filter** from the top menu bar. Then, select from the dropdown menu to specify the Field (denoted with a # and then column name).  

Grids can look like this 6x6 grid with text and an icon.
<br>
 
<img width="592" alt="Screenshot 2023-05-23 at 11 16 01 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/07347a2f-9861-4834-b0c4-d8f1cd72d6ae">
<br>
<br>
Designs using a grid could even look like the 4-quadrant keyboard below. The goal of the OS-DPI is to allow simulation of any UI the designer intends to create. 
<br>
<br>
<img width="592" alt="Screenshot 2023-05-23 at 11 16 11 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/85d97f95-619e-4377-92a6-a5f5acb60229">



## Properties

### Fill Items
When checked the row and column fields from the content are ignored and the items are filled into
the grid left to right and top down.

### Rows
Integer number of rows in the grid when Fill Items is checked.

### Columns
Integer number of columns in the grid with Fill Items is checked.

### Scale
The size of the Grid relative to the other components in the
same [[stack]].

### Name
The name of the Grid. This property is used in
[[actions]] to specify the [origin](Actions#Origin) of an event.

### Background
The [[color]] of the background in the Grid.

## Components you may add

### Filter

Filters allow you to limit the rows from your content that will be displayed in this Grid.

#### Field
The field from the content to test. For example `#label.

#### Operator
The comparison operator to apply to the field. Possible values include:
* `equals`: select rows where the field equals the value.
* `less than`: select rows where the field is less than the value.
* `greater than`: select rows where the field is greater than the value.
* `starts with`: select rows where the field starts with the value.
* `empty`: select rows where the field is empty.
* `not empty`: select rows where the field is not empty.

#### Value
The value to compare. It can be a string like `"Clear"`, a **State** like `$mode`, another **Field** like `#name`, or a combination of these.

## Backlinks
* [[Stack]]
	* [[Grid]]
* [[Tab Panel]]
	* [[Grid]]
* [[Layout]]
	* [[Grid]]
* [[Page]]
	* [[Grid]]
* [[Terminology]]
	* | Term                             | Definition                                                                                                                                                                                                                                                | Example                                                                                                                          |
| **[[Audio]]**                    | Customizable component within Layout. Compatible formats are: mp4, ogg, webM, WAV.                                                                                                                                                                        |                                                                                                                                  |
| **Abbreviation expansion**       | Feature where one types in an abbreviation and the program automatically expands it.                                                                                                                                                                      |                                                                                                                                  |
| **[[Action]]**                   | A user-initiated event.                                                                                                                                                                                                                                   | Pressing a Button in a named control (the origin) will trigger changes to the state (an update) if any given conditions are met. |
| **[[Button]]**                   | A minimally customizable component within Layout. Can customize the button's label, scale, and background color.                                                                                                                                          |                                                                                                                                  |
| **CSS** (cascading style sheets) | A style sheet language used for creating a document written in a markup language such as HTML.                                                                                                                                                            | [CSS examples and tutorial](https://www.w3schools.com/css/default.asp)                                                           |
| **Conditions**                   | A comparison involving states and fields that determines whether the action gets triggered.                                                                                                                                                               |                                                                                                                                  |
| **[[Content]]**                  | Tab that lists the media and the spreadsheet linked and uploaded to the current design.                                                                                                                                                                   |                                                                                                                                  |
| **Cues**                         | What visual things happen when you are selecting something.                                                                                                                                                                                               | A colored overlay, an icon fills up, a circle appears over the icon.                                                             |
| **Declarative programming**      | A non-imperative style of programming that requires users to describe the intended results without requiring they list the specific commands or steps that must be performed.                                                                             |                                                                                                                                  |
| **Designer interface**           | The level at which researchers work; uses declarative programming. This is where most members of OS-DPI will be working. You can design the layout and program responses in the DSL (domain specific language).                                           |                                                                                                                                  |
| **[[Display]]**                  | Blank space that may function as a “message window” for any desirable text.                                                                                                                                                                               |                                                                                                                                  |
| **Event**                        | See definition for Action                                                                                                                                                                                                                                 |                                                                                                                                  |
| **Field**                        | A named column from a spreadsheet containing content. Names begin with #                                                                                                                                                                                  | #label                                                                                                                           |
| **[[Gap]]**                      | A blank space between components.                                                                                                                                                                                                                         |                                                                                                                                  |
| **[[Grid]]**                     | Any combination of rows and columns that can be filled with text, images, etc.                                                                                                                                                                            |                                                                                                                                  |
| **[[Layout]]**                   | The arrangement of varying components that the designer can manipulate to create a design. Components can be added, deleted, moved up and down (e.g., audio, buttons, grids, etc).                                                                        |                                                                                                                                  |
| **[[Logger]]**                   | A component that allows tracking of any $State or #Field to log.                                                                                                                                                                                          | Choosing to log content output.                                                                                                  |
| **[[Methods]]**                  | Tab that controls which access method(s) will be compatible with the user interface (UI). It is about mapping the low-level browser events into things that activate the rules and actions.                                                               |                                                                                                                                  |
| **[[Modal Dialog]]**             | A pop up window that forces users to interact with it before returning to previous (parent) application.                                                                                                                                                  |                                                                                                                                  |
| **Origin**                       | Located within the Action tab, names the component of the Layout to be edited to perform an action.                                                                                                                                                       | The action originates in the keyboard.                                                                                           |
| **OS-DPI**                       | Acronym for Open-Source Design and Programmer Interface, a robust AAC design platform that supports simulation and testing of UI designs common across AAC software applications and exploration of novel interface configurations for research purposes. |                                                                                                                                  |
| **[[Patterns]]**                 | Tab that is primarily intended for switch access. Think, how scanning patterns will occur. Patterns have an endless combination of ways they can be designed.                                                                                             | [Simple patterns examples](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Patterns-Tutorial)                                |
| **Predict**                      | An action that can be utilized if the intended event is to predict text under set conditions.                                                                                                                                                             |                                                                                                                                  |
| **Programmer Interface**         | The level at which computer scientists (coders) work.                                                                                                                                                                                                     |                                                                                                                                  |
| **[[Radio]]**                    | A component that may be added within a Page on the Layout tab.                                                                                                                                                                                            |                                                                                                                                  |
| **Sequenced data**               | Where order matters.                                                                                                                                                                                                                                      | Component order of arrangement in the Layout tab matters and the order is reflected in the design.                               |
| **[[Speech]]**                   | A component in Layout that allows the designer to program speech into the design.                                                                                                                                                                         |                                                                                                                                  |
| **[[Stack]]**                    | Located in the Layout tab, elements are placed adjacent either in a row or column.                                                                                                                                                                        |                                                                                                                                  |
| **State variable**               | A variable that is shared among controls. Their names start with $ symbol.                                                                                                                                                                                | $Display                                                                                                                         |
| **[[Tab Control]]**              | Layout component that allows the designer to create one design with multiple tabs to toggle between.                                                                                                                                                      |                                                                                                                                  |
| **User interface (UI)**          | Design created for an intended user.                                                                                                                                                                                                                      |                                                                                                                                  |
| **Value**                        | State variables have a value. The value is determined in the columns of excel spreadsheets                                                                                                                                                                | The column labeled *Speak* has values that differ among rows.                                                                    |
| **[[VSD]]**                      | An acronym for visual scene display; an interactive image with hotspots that can be activated to produce any combination of actions (e.g., speech, text).                                                                                                 |                                                                                                                                  |
