## Origin

The `name` of the component where the event occurred. For example, your grid might be named `conjugateGrid` as in the example below.

## Event

The `event` that occurred. For the present `press` is the only value but this list may grow as we flesh out the system. For example, `long press` might become an event.

## Conditions

Conditions allow us to limit when an action can be activated. Each condition is an expression that if true or not empty will allow the rule to activate if the origin and event fields match. 

<img src="images/actions.png" align="right" width="400">

Consider this screenshot from the `60.osdpi` example. 

* The condition in the first row tests to see if the `#label` field is equal to the string `Morph`. This only happens for the **Morph** button in the grid.
* `#group` in the second row is testing if the `#group` field associated with the current event is not empty. If it isn't then the [update](Action-Updates) will set the `$group` state variable to its value.
* In the fourth row we are testing several conditions. They all have to be true for the action to activate. The `#label` has to be the constant string `Speak` **and** the `$Again` state variable has to be non-empty **and** the `$Display` has to be empty. This action allows the user to repeat their last utterance.

## Updates

When an action is triggered it applies the updates specified here. Each update consists of a [State](State) and a `New value` field. 

In the `State` field you'll enter the name of a state variable you want to update. The editor will offer a list of variables that it knows about; you can select choices from this list using the arrow keys, Enter will finish typing the highlighted entry.

The `New value` field can be:
* Another State variable to copy its value.
* A constant such as a number or a string. Strings are surrounded by either single or double quote marks. 
* An expression involving state variables and constants such as `$page + 1`.
* A [function](Action-update-functions) call.

Again consider the screenshot above.

* In the first row, the update sets the `$modalOpen` state variable to 1 causing the [Modal Dialog](ModalDialog) to open.
* In the second row it sets the `$group` variable to the value of the `#group` field from the [Content](Content).
* In the third row, both updates set the variable to the empty string.
* The fourth update copies the value of the variable `$Again` into the `$Speak` variable which causes it to be spoken.
* In the sixth row, the first update adds the word from the `#label` field of the [Content](Content) to the `$Display` variable.
* In the eighth row, we are closing the modal dialog and replacing the last word in the display with the value from the `#label` field. 

## Update functions

These are the functions that can be used in action updates.

| Function | Result |
|--------|--------|
| `append(value)` | appends the value to a list |
| `empty()` | make an empty list |
| `increment(value)` | Add the value to the state |
| `add_word(value)` | Catenate the string in value to the string in the state with a space between|
| `add_letter(value)` | Catenate the string in value to the string in the state without a space.|
| `replace_last(value)` | Replace the last word in the state with a new word |

This sparse list of functions is by no means complete; we have written them as we needed them. Just tell us what you need; they are generally pretty easy to write.