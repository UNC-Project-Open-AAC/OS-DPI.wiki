# Methods

The **Methods** component determines which access method(s) will be compatible with the user interface (UI). Direct and indirect access methods are usable in the OS-DPI. 

* _Direct access_ - eye-gaze, pointing, and mouse. As the designer, you decide which direct access method to simulate. The OS-DPI does not distinguish between eye-gaze and pressing (using a mouse). Both eye-gaze and pressing methods can be simulated using the pre-loaded mouse method.
 
* _Indirect access_ - scanning with a switch. Scanning may be the option that a designer would like to simulate with the OS-DPI. Switch scanning works by connecting one or more switches to a communication device. The AAC user will activate the switch using whatever part of their body they can control with ease. They then select what they want to say by activating the switch to control a scanning Pattern on the screen. The OS-DPI can recognize any switch that is connected to a device.

The Methods panel has pre-loaded both direct and indirect access methods. Switch, Pointer dwell, and Mouse are default Methods as they are commonly used AAC access methods. However, the designer can decide which method(s) to activate, how to name them, and how many will be active at a time. There is no limit on how many methods are loaded into the design. 
 
<img width="557" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/283e007e-205c-44e9-bb40-0210fdcbbbb9">

<br>

<img width="558" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/01e5fe2c-0ffa-416b-a922-16f2960dc9ce">


The method that has the blue "Active" box checked will be activated. Multiple methods can be active at the same time.

## How to Implement Methods

First, you will need to decide the access methods you are intending to simulate.

### Direct Selection Methods

**_Want the intended user to access OS-DPI with a pointing device?_**

Follow along with this UI example created by the Project Open team. The intended user for this design utilized a head pointer for access. 

1. Select Pointer dwell. This method will activate buttons by hovering over the button for the determined dwell time.
2. In the box "Name", we changed the name to Pointer Dwell Home to differentiate it from another pointing method with a quicker dwell time (see discussion below). 
3. Check the box "Active".
4. Timers 

<img width="435" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/34a3040b-1692-46bf-8466-61783ac7e8b1">


**_Want the intended user to access OS-DPI with a mouse or finger?_**

2. Select Mouse - button is activated through direct selection. 

### Indirect Selection Methods

1. 2 switch - allows the designer to designate which keys (or series of keys) will activate a button, or sections of buttons through scanning patterns. The default name is "2 switch" but can be renamed.




## Components you may add
* [[Method]]

## Backlinks
* [[Terminology]]
	* **[[Methods]]** - this is about mapping the low-level browser events into things that activate the rules and actions. The Methods component determines which access method(s) will be compatible with the user interface (UI).
