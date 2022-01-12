Conditions allow us to limit when an action can be activated. Each condition is an expression that if true or not empty will allow the rule to activate if the origin and event fields match. 

<img src="../images/actions.png" align="right" width="600">

Consider this screenshot from the `60.osdpi` example. 

* The condition in the first row tests to see if the `#label` field is equal to the string `Morph`. This only happens for the **Morph** button in the grid.
* `#group` in the second row is testing if the `#group` field associated with the current event is not empty. If it isn't then the [update](Action-Updates) will set the `$group` state variable to its value.
* In the fourth row we are testing several conditions. They all have to be true for the action to activate. The `#label` has to be the constant string `Speak` **and** the `$Again` state variable has to be non-empty **and** the `$Display` has to be empty. This action allows the user to repeat their last utterance.