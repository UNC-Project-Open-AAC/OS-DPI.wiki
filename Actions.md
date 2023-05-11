# Actions

The Actions tab allows modifying the response of the system to user inputs. A growing list of actions can be assigned to buttons through declarative programming. 

An Action is an event that occurs when changes to the [State](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Terminology) match any programmed [Conditions](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Terminology). 

For example, in the design pictured below there are two Actions defined.
1. If the Action originates in the grid, when an icon is selected the display window will add the #label and the label text will appear in the display window. Selecting the icon "I" will add "I" to the display window.

2. If the Action originates in the CLEAR button, when CLEAR is selected, the display window contents will be cleared. 

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/09f81b87-9939-454b-9bc0-1d46d7169b92">.

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/79da15ce-dd74-46cf-a526-9285efadb723">





## Components you may add

- [Action](Action)
