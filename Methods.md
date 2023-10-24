# Methods

The **Methods** component determines which access method(s) will be compatible with the user interface (UI). Direct and indirect access methods are usable in the OS-DPI. 

<img width="557" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/283e007e-205c-44e9-bb40-0210fdcbbbb9">

* _Direct access_ - eye-gaze, pointing, and mouse. As the designer, you decide which direct access method to simulate. The OS-DPI does not distinguish between eye-gaze and pressing (using a mouse). Both eye-gaze and pressing methods can be simulated using the pre-loaded mouse method.
 
* _Indirect access_ - scanning with a switch. Scanning may be the option that a designer would like to simulate with the OS-DPI. Switch scanning works by connecting one or more switches to a communication device. The AAC user will activate the switch using whatever part of their body they can control with ease. They then select what they want to say by activating the switch to control a scanning Pattern on the screen. The OS-DPI can recognize any switch that is connected to a device.

The Methods panel has pre-loaded both direct and indirect access methods. Switch, Pointer dwell, and Mouse are default Methods as they are commonly used AAC access methods. However, the designer can decide which method(s) to activate, how to name them, and how many will be active at a time. There is no limit on how many methods are loaded into the design. 
 
The method that has the blue "Active" box checked will be activated. Multiple methods can be active at the same time.

<br>

<img width="720" alt="methods active circled" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/b6b2ba4a-81f3-4994-91a8-0875c2f128c5">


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
5. Decide what you want the mouse to do by adding and editing Pointer Handlers. Click Add --> Pointer Handler. 
> *  The first Pointer Handler in the example UI signals "Pointer down". This registers as a mouse click or finger press in the OS-DPI. The response is set to "activate" so that the icon or button is selected and activated when pressed.
> *  The second Pointer Handler in the example UI signals "Pointer enter". When the mouse cursor enters into the perimeter of the icon, the cue (which is set to yellow overlay) is activated and the icon turns yellow. 
> * The last Pointer Handler in the example UI signals "Pointer leave". When the mouse cursor leaves the perimeter of the icon, the cue is cleared.
6. Add a Timer Handler. Click Add --> Timer Handler. 
> * In our example, the signal is set to Timer Complete so that when the user has hovered over the intended icon or button, the timer handler will signal the dwell time threshold has been met and the icon or button can be activated.

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/fb2479af-f0e8-4c07-868a-c2a1dc153e00">


***


**_Does the intended user use direct selection with a specified dwell time?_**

Follow along with this UI example created by the Project Open team. The intended user for this design utilizes direct selection (eye gaze) as their access method. 

<img width="910" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/1523fcf4-f276-413b-936d-efb7298feecd">


1. In the Methods tab, select Pointer dwell. This method will activate icons by hovering over the icon for the determined dwell time.
2. Check the Active box.
3. You may change the name to anything you like. 
4. You may also edit the Pointer Handler components to change the debounce time to faster or slower. This will require the user to hover over the icon or button to respond. In the UI example above, all Pointer Handler debounce times are the same. 
5. Decide what you want the pointer to do.
*  The first Pointer Handler in the example UI signals "Pointer enter". This registers as a mouse click in the OS-DPI, as the OS-DPI does not distinguish between mouse clicking and eye gaze selection. The response is set to "cue" and "start timer"
so that the yellow overlay cue appears and the timer for the dwell starts counting.
*  The second Pointer Handler in the example UI signals "Pointer leave". When the mouse cursor leaves the perimeter of the icon, the cue is cleared.
* The third Pointer Handler in the example UI signals "Pointer down". This allows the user (or designer) to press down on the mouse to activate an icon.  
* Lastly, this design has a Timer Handler component. 

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/1f1177a1-0a4c-4f5c-92de-ada7bfef5006">

***

### Indirect Selection Methods


**_Does the intended user utilize scanning?_**

Follow along with this UI example created by the Project Open team. The intended user for this design utilizes indirect selection with scanning row by row as their access method. 

<img width="956" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/5931e1a6-7c32-45e0-9375-e16cd6c332c1">

1.  In the Methods tab, select 2 switch. This Method allows the designer to designate which keys (or series of keys) will activate a button, or sections of buttons through scanning patterns. The default name is "2 switch" but can be renamed to anything you choose.
2. Decide how you want the scanning Patterns to be handled. This means that the designer decides which keys will cycle through the scanning pattern. The OS-DPI has two Key Handlers as a default in this Method. 
* The first Key Handler signal in the example UI has the signal set to "Key Up" and the Keys to perform this function are set to Space and Right Arrow. These can be customized according to your design.
* The second Key Handler signal in the example UI also has the signal set to "Key Up" but always for the Left Arrow Keys to perform this function too. Each of these Key designations can be customized according to your design.

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/6b16f095-4cb1-4529-aab7-82b2198b249c">



## Components you may add
* [[Method]]

## Backlinks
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
