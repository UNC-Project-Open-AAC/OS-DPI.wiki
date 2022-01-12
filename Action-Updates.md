When an action is triggered it applies the updates specified here. Each update consists of a [State](State) and a `New value` field. 

In the State field you'll enter the name of a state variable you want to update.

The `New value` field can be:
* Another State variable to copy its value.
* A constant such as a number or a string. Strings are surrounded by either single or double quote marks. 
* An expression involving state variables and constants such as `$page + 1`.
* A [function](Action-update-functions) call.

<img src="../images/actions.png" width="600" align="right">

Consider some actions from this screenshot of the Actions tab in the `60.osdpi` example.

* In the first row, the update sets the `$modalOpen` state variable to 1 causing the [Modal Dialog](ModalDialog) to open.
* In the second row it sets the `$group` variable to the value of the `#group` field from the [Content](Content).
* In the third row, both updates set the variable to the empty string.
* The fourth update copies the value of the variable `$Again` into the `$Speak` variable which causes it to be spoken.
* In the sixth row, the first update adds the word from the `#label` field of the [Content](Content) to the `$Display` variable.
* In the eighth row, we are closing the modal dialog and replacing the last word in the display with the value from the `#label` field. 

