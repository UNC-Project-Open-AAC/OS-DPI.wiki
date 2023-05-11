# Actions

The Actions tab allows modifying the response of the system to user inputs. A growing list of actions can be assigned to buttons through declarative programming. 

An Action is an event that occurs when changes to the [State](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Terminology) match any programmed [Conditions](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Terminology). 

For example, in the design pictured below there are two Actions defined.
1. If the Action originates in the grid, when an icon is selected the display window will add the #label and the label text will appear in the display window. Selecting the icon "I" will add "I" to the display window.

2. If the Action originates in the CLEAR button, when CLEAR is selected, the display window contents will be cleared. 

<img width="639" alt="Screenshot 2023-05-11 at 10 06 27 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/830441e0-e025-4cc0-aba9-5c3367e661ed">

<img width="603" alt="Screenshot 2023-05-11 at 10 08 16 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/346413f2-91b4-4d87-9d07-fd619dc4ef73">


## Components you may add

- [Action](Action)
