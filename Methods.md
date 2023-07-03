# Methods

The **Methods** component determines which access method(s) will be compatible with the user interface (UI). Direct and indirect access methods are usable in the OS-DPI. 

<img width="557" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/283e007e-205c-44e9-bb40-0210fdcbbbb9">

* _Direct access_ - eye-gaze, pointing, and mouse. As the designer, you decide which direct access method to simulate. The OS-DPI does not distinguish between eye-gaze and pressing (using a mouse). Both eye-gaze and pressing methods can be simulated using the pre-loaded mouse method.
 
* _Indirect access_ - scanning with a switch. Scanning may be the option that a designer would like to simulate with the OS-DPI. Switch scanning works by connecting one or more switches to a communication device. The AAC user will activate the switch using whatever part of their body they can control with ease. They then select what they want to say by activating the switch to control a scanning Pattern on the screen. The OS-DPI can recognize any switch that is connected to a device.

The Methods panel has pre-loaded both direct and indirect access methods. Switch, Pointer dwell, and Mouse are default Methods as they are commonly used AAC access methods. However, the designer can decide which method(s) to activate, how to name them, and how many will be active at a time. There is no limit on how many methods are loaded into the design. 
 
The method that has the blue "Active" box checked will be activated. Multiple methods can be active at the same time.

<br>

<img width="558" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/01e5fe2c-0ffa-416b-a922-16f2960dc9ce">


***



## How to Implement Methods

First, you will need to decide the access methods you are intending to simulate.

### Direct Selection Methods

**_Does the intended user use direct selection?_**

Follow along with this UI example created by the Project Open team. The intended user for this design utilizes direct selection (mouse) as their access method. 

<img width="933" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/ae137feb-a71f-4c69-b8f7-f6a7520ea89d">

1. In the Methods tab, select Mouse. 
2. Check the Active box.
3. You may change the name to anything you like. 
4. You may also edit the Pointer Handler components to change the debounce time to faster or slower. This will require the user to touch and hold (or click and hold) on an icon/button to respond. In the UI example above, all Pointer Handler debounce times are the same. 
5. The first Pointer Handler in the example UI signals "Pointer down". This registers as a mouse click or finger press in the OS-DPI. The response is set to "Activate" so that the icon or button is selected and activated when pressed.
6. The second Pointer Handler in the example UI signals "Pointer enter". When the mouse cursor enters into the perimeter of the icon, the cue (which is set to yellow overlay) is activated and the icon turns yellow. 
7. The last Pointer Handler in the example UI signals "Pointer leave". When the mouse cursor leaves into the perimeter of the icon, the cue is cleared.

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/fb2479af-f0e8-4c07-868a-c2a1dc153e00">


***


**_Does the intended user use direct selection with a specified dwell time?_**

Follow along with this UI example created by the Project Open team. The intended user for this design utilizes direct selection (eye gaze) as their access method. 

<img width="910" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/1523fcf4-f276-413b-936d-efb7298feecd">


1. In the Methods tab, select Pointer dwell. This method will activate buttons by hovering over the button for the determined dwell time.
2. Check the Active box.
3. You may change the name to anything you like. 

<img width="435" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/34a3040b-1692-46bf-8466-61783ac7e8b1">


**_Does the intended user use indirect selection?_**

2. Select Mouse - button is activated through direct selection. 

### Indirect Selection Methods

1. 2 switch - allows the designer to designate which keys (or series of keys) will activate a button, or sections of buttons through scanning patterns. The default name is "2 switch" but can be renamed.




## Components you may add
* [[Method]]

## Backlinks
* [[Terminology]]
	* **[[Methods]]** - this is about mapping the low-level browser events into things that activate the rules and actions. The Methods component determines which access method(s) will be compatible with the user interface (UI).
