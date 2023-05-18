Action is a component that may be added within the Actions tab panel. An Action is an event that occurs when changes to the [State](Terminology) match any programmed [Conditions](Terminology). For example, when a CLEAR button is pressed the State of the display window is changed to have the contents erased, when the Condition of button text = ‘CLEAR’ matches. 

<img width="771" alt="Screenshot 2023-04-14 at 11 48 33 AM" src="https://user-images.githubusercontent.com/113473933/232092555-d0ca53ac-f580-4bcf-976d-a8d1a1f9ed31.png">

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5843f88b-7fff-454f-bf82-5cb3434e0c17"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example Declarative Programming for Common Actions</span></h3><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Origin | Condition | State | New Value
-- | -- | -- | --
grid | #label = 'Speak' | $Speak | $Display
space |   | $Display | add_letter('')
keyboard |   | $prefix | add_letter(#label)
|   | | $Display | add_letter(#label)
predict | $prefix | $Display$prefix | replace_last(#label + ' ')''

</div></b>

Origin refers to where the action originates in the design (e.g., layout, grid, homepage).

> Note: The rule is the first action in the list always wins. In the screenshot below, the Action that uses #pronounce must be listed first, otherwise the first action of speaking the label (i.e., “it”) will be triggered. 

> <img width="548" alt="Screenshot 2023-05-01 at 2 18 19 PM" src="https://user-images.githubusercontent.com/113473933/235504904-f2b5e2b2-3f08-436d-8e65-0881ba0553dd.png">

## Backlinks
* [[Cue Circle]]
	* The Cues that fill depend on a [[Timer]] to enable them to gradually fill and then trigger an [[Action]].
* [[Cue Fill]]
	* The Cues that fill depend on a [[Timer]] to enable them to gradually fill and then trigger an [[Action]].
* [[Actions]]
	* [[Action]]
* [[Terminology]]
	* **[[Action]]** - a user-initiated event. For example, pressing a button in a named control (the origin) will trigger changes to the state (an update) if any given conditions are met. 
