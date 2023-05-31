# Logger

Use the Logger component to create a timestamped log of OS-DPI States and Fields. When logging is active a small pulsing dot will appear in the upper right of the display. You may tweak the appearance of the dot using the [[Customize]] component.

You may download the log entries using the menu File -> Save logs. You may clear the logs using File -> Clear logs.

## Properties

### State Name
Enter the name of the State variable controlling logging. The default is $Log. Set the value of this variable to 'on' to start logging and to the empty string to disable it. If you want to begin logging without user interaction, set the value in the "init" Action.

### Log Until
Enter the date on which logging will cease.

### Log These
Enter the names of State variables and Fields which you want logged.

## Backlinks
* [[Layout]]
	* [[Logger]]
* [[Page]]
	* [[Logger]]
* [[Terminology]]
	* **[[Logger]]** - a component that allows tracking of any $State or #Field to log. An example might be choosing to log content output. 
