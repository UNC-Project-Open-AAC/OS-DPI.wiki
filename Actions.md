# Actions

An **Action** is an event that occurs when changes to the [State](Terminology) match any programmed [Conditions](Terminology). An Action can be as simple as clicking on a button to clear the display window. Or, an Action can activate word prediction. Actions are determined by the UI designer to make the UI respond how ever they decide. A growing list of Actions can be assigned to buttons through declarative programming. 

<img width="771" alt="Screenshot 2023-04-14 at 11 48 33 AM" src="https://user-images.githubusercontent.com/113473933/232092555-d0ca53ac-f580-4bcf-976d-a8d1a1f9ed31.png">


### Example

In the design pictured below there are two **Actions** defined.
1. If the **Action** originates in the grid, selecting an icon will add the label text to the display window. As seen in the grid screenshot, selecting the icon "I" has added "I" to the display window.

2. If the **Action** originates in the CLEAR button, selecting CLEAR will result in the display window contents being cleared. 

<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/79da15ce-dd74-46cf-a526-9285efadb723">
<br>
<br>
<img width="474" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/09f81b87-9939-454b-9bc0-1d46d7169b92">.


***
## How to Create an Action

1. Click on **Add** > **Action** 

2. Fill in the **Origin** box. Origin refers to where the action originates in the design (e.g., layout, grid, homepage) and the **_Name_** that you have given that component. 

> Example: If you want the Action to originate in a grid that you have named "Core". Then in the box for Origin, you would type _core_. 

<img width="480" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/ecd0c3f0-d950-4e93-9f2c-5ac91dd65d26">

3. Fill in the **State** box. State refers to shared variables (i.e., a variable that is shared among controls. State variables start with $ symbol (e.g., $Display). A single **Action** can have multiple **States**. To add more **States**, click **Add** > **Update**.

4. Fill in the **New Value** box. **New Value** refers to the updated **Condition** for the **Action**. 
> Example: If you want to design a grid-based UI where icons with text are treated as words and added to the display window when selected, then the **New Value **box would need to be filled with "add_word(#fill_display). This will tell the OS-DPI system to treat the data in your spreadsheet as a word. When the word is added to the display window a space will automatically be placed after the word. In this example, #fill_display is the name of a column in the spreadsheet that lists all of the words that could be added to the display window.

5. If there is a **Condition**, fill that box in. **Condition** refers to the comparison between **States** and **Fields** that determines whether the **Action** gets triggered. If the **Condition** box is left blank, the **Action** will occur anytime the button is selected. A single **Action** can have multiple **Conditions**. To add more **Conditions**, click **Add** > **Condition**.
> Example: If you want to design a UI where words in the display window are spoken when the Speak button is selected, then add you have to specify the **Condition**. For Condition insert _#label='Speak'_. The **Condition** here is that we only want this **Action** to occur when the Condition is met that the button _#label = Speak_. 

**Note:** The rule is the first **Action** in the list always wins. In the screenshot below, the **Action** that uses #pronounce must be listed first, otherwise the first action of speaking the label (i.e., “it”) will be triggered. 

<img width="548" alt="Screenshot 2023-05-01 at 2 18 19 PM" src="https://user-images.githubusercontent.com/113473933/235504904-f2b5e2b2-3f08-436d-8e65-0881ba0553dd.png">

For more detail on creating **Actions**, check out [this tutorial](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Tutorial-to-Create-a-Simple-Grid-plus-Display-Bar) for creating a simple grid. 



<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5843f88b-7fff-454f-bf82-5cb3434e0c17"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example Declarative Programming for Common Actions</span></h3><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Origin | Condition | State | New Value
-- | -- | -- | --
grid | #label = 'Speak' | $Speak | $Display
space |   | $Display | add_letter('')
keyboard |   | $prefix | add_letter(#label)
|   | | $Display | add_letter(#label)
predict | $prefix | $Display$prefix | replace_last(#label + ' ')''

</div></b>

## Backlinks
* [[Response]]
	* **emit**: emit the low-level event so that it can be processed by [[Actions]]
* [[Socket Handler]]
	* The service may respond with a UTF-8 JSON encoded message that will be passed to the [[Actions]] as
the [Response](Responses) is **emit**. Other responses will ignore the returned values.
