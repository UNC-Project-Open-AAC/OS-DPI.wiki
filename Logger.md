# Logger

Use the Logger component to create a timestamped log of OS-DPI States, Fields and low-level browser events. When logging is active a small pulsing dot will appear in the upper right of the display. You may tweak the appearance of the dot using the [[Customize]] component.

You may download the log entries using the menu File -> Save logs. You may clear the logs using File -> Clear logs.

## Properties

### State Name
Enter the name of the State variable controlling logging. The default is $Log. Set the value of this variable to 'on' to start logging and to the empty string to disable it. If you want to begin logging without user interaction, set the value in the "init" Action.

### Log Until
Enter the date on which logging will cease.

### Log These
Enter the names of State variables and Fields which you want logged.

### Log These Events
Enter the names of low-level browser events you'd like logged. This is an advanced feature for researchers wanting to log the details of
user interactions. Examples of events you might want to log are: [pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) and [keyboard events](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent). Each logged event will
include all the properties of the event that are strings, numbers or booleans.

## Backlinks
* [[Layout]]
	* [[Logger]]
* [[Page]]
	* [[Logger]]
* [[Terminology]]
	* **[[Logger]]** - a component that allows tracking of any $State or #Field to log. An example might be choosing to log content output. 
