# Actions

Action is a component that may be added within the Actions tab panel. An Action is an event that occurs when changes to the [State](Terminology) match any programmed [Conditions](Terminology).  A growing list of actions can be assigned to buttons through declarative programming. 

<img width="771" alt="Screenshot 2023-04-14 at 11 48 33 AM" src="https://user-images.githubusercontent.com/113473933/232092555-d0ca53ac-f580-4bcf-976d-a8d1a1f9ed31.png">


For example, in the design pictured below there are two Actions defined.
1. If the Action originates in the grid, when an icon is selected the display window will add the #label and the label text will appear in the display window. Selecting the icon "I" will add "I" to the display window.

2. If the Action originates in the CLEAR button, when CLEAR is selected, the display window contents will be cleared. 

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/09f81b87-9939-454b-9bc0-1d46d7169b92">.

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/79da15ce-dd74-46cf-a526-9285efadb723">


***


<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5843f88b-7fff-454f-bf82-5cb3434e0c17"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example Declarative Programming for Common Actions</span></h3><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Origin | Condition | State | New Value
-- | -- | -- | --
grid | #label = 'Speak' | $Speak | $Display
space |   | $Display | add_letter('')
keyboard |   | $prefix | add_letter(#label)
|   | | $Display | add_letter(#label)
predict | $prefix | $Display$prefix | replace_last(#label + ' ')''

</div></b>

* Origin refers to where the action originates in the design (e.g., layout, grid, homepage).
* Condition refers to the comparison between states and fields that determines whether the action gets triggered.
* State refers to the shared variables.
* New Value refers to the updated condition for the action.



> Note: The rule is the first action in the list always wins. In the screenshot below, the Action that uses #pronounce must be listed first, otherwise the first action of speaking the label (i.e., “it”) will be triggered. 

<img width="548" alt="Screenshot 2023-05-01 at 2 18 19 PM" src="https://user-images.githubusercontent.com/113473933/235504904-f2b5e2b2-3f08-436d-8e65-0881ba0553dd.png">

## Backlinks
* [[Cue Circle]]
	* The Cues that fill depend on a [[Timer]] to enable them to gradually fill and then trigger an [[Action]].
* [[Cue Fill]]
	* The Cues that fill depend on a [[Timer]] to enable them to gradually fill and then trigger an [[Action]].
* [[Actions]]
	* [[Action]]
* [[Terminology]]
	* **[[Action]]** - a user-initiated event. For example, pressing a button in a named control (the origin) will trigger changes to the state (an update) if any given conditions are met. 




## Components you may add

- [[Action]]
