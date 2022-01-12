When an action is triggered it applies the updates specified here. Each update consists of a [State](State) and a `New value` field. 

In the State field you'll enter the name of a state variable you want to update.

The `New value` field can be:
* Another State variable to copy its value.
* A constant such as a number or a string. Strings are surrounded by either single or double quote marks. 
* An expression involving state variables and constants such as `$page + 1`.
* A [function](Action update functions) call.