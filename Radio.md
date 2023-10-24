# Radio

Description goes here

## Properties

### Scale
The size of the Radio relative to the other components in the
same [[stack]].

### Label
String

### State Name
String

### Unselected
The color when the option is not selected.

### Selected
The color when the option is selected.

## Components you may add

- [Filter](Grid#Filter): the button will be enabled if the filter selects any
  rows.
- ### Option
    #### Name
    The label on the option button.
    #### Value
    The value that will be assigned to the **State Name**.

## Backlinks
* [[Stack]]
	* [[Radio]]
* [[Tab Panel]]
	* [[Radio]]
* [[Layout]]
	* [[Radio]]
* [[Page]]
	* [[Radio]]
* [[Terminology]]
	* | Term                             | Definition                                                                                                                                                                                                                                             | Example                                                                                                                          |
| **[[Audio]]**                    | customizable component within Layout. Compatible formats are: mp4, ogg, webM, WAV.                                                                                                                                                                     |                                                                                                                                  |
| **Abbreviation expansion**       | feature where one types in an abbreviation and the program automatically expands it.                                                                                                                                                                   |                                                                                                                                  |
| **[[Action]]**                   | a user-initiated event.                                                                                                                                                                                                                                | Pressing a button in a named control (the origin) will trigger changes to the state (an update) if any given conditions are met. |
| **[[Button]]**                   | minimally customizable component within Layout. Can customize label, scale, and background color.                                                                                                                                                      |                                                                                                                                  |
| **CSS** (cascading style sheets) | a style sheet language used for creating a document written in a markup language such as HTML                                                                                                                                                          |                                                                                                                                  |
| **Conditions**                   | a comparison involving states and fields that determines whether the action gets triggered                                                                                                                                                             |                                                                                                                                  |
| **[[Content]]**                  | tab that lists the media and spreadsheet linked and uploaded to the current design.                                                                                                                                                                    |                                                                                                                                  |
| **Cues**                         | what visual things happen when you are selecting something.                                                                                                                                                                                            | A colored overlay, icon fills up, a circle appears.                                                                              |
| **Declarative programming**      | a non-imperative style of programming that requires users to describe the intended results without requiring they list the specific commands or steps that must be performed                                                                           |                                                                                                                                  |
| **Designer Interface**           | the level at which researchers work, uses declarative programming. This is where most members of OS-DPI will be working. You can design the layout and program responses in the DSL (domain specific language).                                        |                                                                                                                                  |
| **[[Display]]**                  | blank space that may function as a “message window” for any desirable text                                                                                                                                                                             |                                                                                                                                  |
| **Event**                        | see definition of Action                                                                                                                                                                                                                               |                                                                                                                                  |
| **Field**                        | a named column from a spreadsheet containing content. Names begin with #                                                                                                                                                                               | #label                                                                                                                           |
| **[[Gap]]**                      | A blank space between components                                                                                                                                                                                                                       |                                                                                                                                  |
| **[[Grid]]**                     | Any combination of rows and columns that can be filled with text, images, etc.                                                                                                                                                                         |                                                                                                                                  |
| **[[Layout]]**                   | The arrangement of varying components that the designer can manipulate to create a design. Components can be added, deleted, moved up and down (e.g., audio, buttons, grids, etc).                                                                     |                                                                                                                                  |
| **[[Logger]]**                   | a component that allows tracking of any $State or #Field to log.                                                                                                                                                                                       | Choosing to log content output.                                                                                                  |
| **[[Methods]]**                  | this is about mapping the low-level browser events into things that activate the rules and actions. The Methods component determines which access method(s) will be compatible with the user interface (UI).                                           |                                                                                                                                  |
| **[[Modal Dialog]]**             | a pop up window that forces users to interact with it before returning to previous (parent) application                                                                                                                                                |                                                                                                                                  |
| **Origin**                       | located within the Action tab, names the component of the Layout to be edited to perform an action.                                                                                                                                                    |                                                                                                                                  |
| **OS-DPI**                       | acronym, Open-Source Design and Programmer Interface, a robust AAC design platform that supports simulation and testing of UI designs common across AAC software applications and exploration of novel interface configurations for research purposes. |                                                                                                                                  |
| **[[Patterns]]**                 | primarily intended for switch access. Think, how scanning patterns will occur.                                                                                                                                                                         |                                                                                                                                  |
| **Predict**                      | an action that can be utilized if the intended event is to predict text under set conditions                                                                                                                                                           |                                                                                                                                  |
| **Programmer Interface**         | the level at which computer scientists (coders) work                                                                                                                                                                                                   |                                                                                                                                  |
| **[[Radio]]**                    | a component that may be added within a Page on the Layout tab                                                                                                                                                                                          |                                                                                                                                  |
| **Sequenced data**               | where order matters                                                                                                                                                                                                                                    |                                                                                                                                  |
| **[[Speech]]**                   | component in Layout that allows the designer to program speech into the design                                                                                                                                                                         |                                                                                                                                  |
| **[[Stack]]**                    | elements placed adjacent either in a row or column. Found under Layout tab.                                                                                                                                                                            |                                                                                                                                  |
| **State variable**               | a variable that is shared among controls. Their names start with $ symbol (e.g., $Display)                                                                                                                                                             |                                                                                                                                  |
| **[[Tab Control]]**              | Layout component that allows the designer to create one design with multiple tabs to toggle between.                                                                                                                                                   |                                                                                                                                  |
| **User interface (UI)**          | the intended user                                                                                                                                                                                                                                      |                                                                                                                                  |
| **Value**                        | state variables have a value. The value is determined in the columns of excel spreadsheets                                                                                                                                                             | The column labeled Speak has values that differ among rows).                                                                     |
| **[[VSD]]**                      | An acronym for visual scene display; an interactive image with hotspots that can be activated to produce any combination of actions (e.g., speech, text).                                                                                              |                                                                                                                                  |
