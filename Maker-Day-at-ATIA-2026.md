**<p align="center">Welcome to Choose Your Own AAC Adventure!</p>**

Join us as we promote Makers' interactions with the open-source AAC research design/development platform called the Open-Source Design and Programmer Interface [(OS-DPI)](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/About-Project-Open), situated for use within an inclusive design community. 

Everything you need to Choose Your Own AAC Adventure is here, whether you choose to start from scratch or work from an existing user interface (UI) design listed below.  Also, all aspects of the OS-DPI are available on our public [repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) in GitHub for you to refer to any time after Maker Day.

_**Have an idea for a novel UI? [Post](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas) and share it with the larger community!**_

# **Getting Started**

### 1. **Download the Maker Day folder [here.](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)**
This folder contains all the resources that you will need to create each of the four UI destinations (i.e. spreadsheet and media). We’ve also included the completed UIs as .osdpi files so that you can skip ahead to the end of the adventure and realize the final destination. Or, you may choose to open a completed UI and start there.



### 2. **Pick your destination.**

- [Visual scene display](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2026#destination-visual-scene-display)
- [Static universal core board](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-static-universal-core-board)
- [Mandarin-English core board](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-english-mandarin-core-board)
- [Keyboard](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-keyboard)
- [Group Scanning](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-group-scanning)

### 3. **Optional Step: Create a [Github](https://github.com/) account.**
- Join the OS-DPI [Repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) by signing up for a Github account is optional for Maker Day, but having one will allow you to be able to interact with this inclusive community by creating discussion posts, commenting on other projects, asking for help with a design, etc.

### 4. **Begin adventuring!**  

# Destination- Visual scene display

<img width="337" alt="bedroom_VSD" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/278462e6-0115-42aa-8d91-0d9176ba9782">

### **Step 1: Open a new OS-DPI [window.](https://unc-project-open-aac.github.io/OS-DPI/#new)**

### **Step 2: Upload the spreadsheet for the VSD UI.**
- **File** --> **Load sheet**
- Select _bedroom_VSD.xslx_ file from OS-DPI_Maker_Day_Resources.zip [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)

### **Step 3: Upload the content (media).**
- **File** --> **Load** **media**
- Select the images for the UI within the OS-DPI_Maker_Day_Resources.zip [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)

### **Step 4: Create VSD in Layout.**
1. Click on the [**Layout**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Layout) tab
2. Select **Add** --> [**Stack**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Stack)
3. Select **Add** --> [**VSD**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/VSD)
4. The image and the hotspots should now appear on the left side of the OS-DPI window 

### **Step 5: Add Speech.**
1. Select the [**Actions**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions) tab
2. **Add** --> **Action**
3. Fill out the boxes in this way:
- under **Origin**, type vsd
- leave **Conditions** blank
- under **State**, type $speak
- under **New Value**, type #speak
4. Check to see that the speech is working by clicking on any hotspot within the VSD.

### **Optional Step: Change the voice.**
1. Click on **Layout**
2. Click on the dropdown **Speech**
3. A box will open and you can select from any voices available on your machine. 
Want a voice that's not currently available? 
> **Bonus Adventure:** See if you can problem solve this step before asking a Project Open team member for assistance!

### **Step 6: Check to be sure the UI is functioning properly.**
1. On your keyboard, hold **option + D** (Alt + D for Windows) so that the UI fills the screen.
2. The same command (option + D) will close the full screen and return to the designer interface. 

### **Step 7: Add a new hotspot.**
1. Look at the bedroom image.
2. Hover the cursor where you want the left corner of the box to begin. _Tip: aim for the garland on the wall._
3. When you have the cursor where you want the box to start, note those _x_ and _y_ coordinates.
4. Go to the spreadsheet.
5. In Row 5, column E, insert the _x_ coordinate.
6. In Row 5, column F, insert the _y_ coordinate.

<img width="756" alt="Screenshot 2024-01-09 at 11 11 00 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/b7c4fee7-8ae4-46af-af67-e5c09a9ce379">

7. To figure out width _(w)_ move your cursor across screen until you are at the point where you want your hotspot to end. 
- Note the _x_ coordinate. 
- Subtract the _x_ coordinate in the spreadsheet from this number. 
- Enter in sheet row 5, column G. 

8. To figure out height _(h)_ repeat the previous step, find the location where you want the lower right corner of the hotspot to be. 
- Subtract _y_ coordinate in spreadsheet from the _y_ coordinate of your cursor.
- Enter in sheet row 5, column H. 

### **Step 8: Sync the changes in the spreadsheet with the UI.**
- **Save** the spreadsheet.
- Return to OS-DPI file in the browser.
- Select **File** --> **Reload sheet**

_**Congratulations! You made it to the VSD destination! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work with the larger community!**_ 

# Destination- Static universal core board

<img width="620" alt="static core board" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/06c05228-33fb-482c-b45d-e1f1d6063e14">

### **Step 1: Open a new OS-DPI [window.](https://unc-project-open-aac.github.io/OS-DPI/#new)**

To create this core board, you’ll first need to upload the [spreadsheet](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Using-Spreadsheets) where the data is maintained and the content/media (the symbols).

### **Step 2: Upload the spreadsheet for the UI.**
1. **File** --> **Load sheet**
2. Select _Static_Universal_Core.xlsx_ from OS-DPI_Maker_Day_Resources.zip [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)--> Open

### **Step 3: Load Content (media).**
1. Select **File** --> **Load Media**
2. Select _ARASAAC_Open_Source_ from OS-DPI_Maker_Day_Resources.zip [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0) --> select all files --> Open

The words and the symbols needed for this UI have been loaded into the system, (even though you do not _see_ any changes occur yet). Now let’s design the page to display this content.

### **Step 4: Design the page.**
1. Go to [**Layout**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Layout) tab
2. Select **Add** --> [**Grid**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Grid) 

The loaded words and symbols should display in your UI. Now let’s program an action to speak when each button is selected.

### **Step 5: Program a speak action.**
1. Go to [**Actions**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions) tab 
2. Select **Add** --> **Action**
3. Go to **Origin** box --> type ‘grid’
4. Go to **State** box --> type $Speak
5. Go to **New value** box --> type #label
 

_**That’s it! Great work, you’ve created a simple, 36 location UI, that speaks. [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

# Destination- English-Mandarin core board

<img width="620" alt="Screenshot 2024-01-04 at 10 58 05 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/a9e4cc14-3f6a-4842-829b-d658a25c9fa7">

Embarking on this AAC adventure will take you through the steps to create a core board that toggles between English and Mandarin. The completed core board is provided for you. Your challenge is to make it toggle between English and Mandarin.

### **Step One: Upload the English-Mandarin UI in OS-DPI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new).
2. **File** —> **Import** 
3. Select _English_grid.zip_ from the OS-DPI_Maker_Day_Resources [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0).

**You should now see the core board, complete with symbols, on the left side of the screen. The next step is to edit the [spreadsheet](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Using-Spreadsheets) where the data is managed to create a new button to toggle between English and Mandarin symbols.**

### **Step Two: Edit the spreadsheet.**
4. Open the sheet English-Mandarin_grid_demol.xlsx within the OS-DPI_Maker_Day_Resources folder. 
5. In the sheet labeled _Home_, type ‘Mandarin’ in the cell at row 52/column E.  
6. Add a new sheet with the label ‘Mandarin’. 
7. Copy and paste the content from sheet _Home_ to sheet _Mandarin_. 
8. Insert the translation for each word in the **label** column. Or you can translate the entire column using the [Google Translate function](https://workspacetips.io/tips/sheets/translate-languages-in-google-sheets/).  
>  Note: You can translate to any language! See this [Google Sheet as an example.](https://docs.google.com/spreadsheets/d/1NpX9nP5XxtTpQeqb9C_5lXhHuAYId-AlKucc0o-vHFs/edit#gid=0) This function works in the webpage version of Sheets only.  
9. In the _Mandarin_ sheet, type ‘English’ into the spreadsheet in row 52/column E. 
10. Save the sheet. 
11. In the OS-DPI window, select **File** --> **Reload/Load Sheet**

**The Mandarin toggle button now appears in the left bottom corner of the UI grid. Now, we need to create some actions for the button.**

### **Step Three: Add the Mandarin Tab and Grid.**
1.  Go to **Layout** tab
1.  Select **Tab Control tabs** (listed under Display)
1.  Select **Add**  → **Tab**  
1.  Click on the new **Tab** that appeared at the bottom of the Layout list
1.  Select the **Name** box and change the name to **Mandarin**
1.  Within the Mandarin Tab, Select **Add**  → **Grid**  
1.  Select **Add** -> **Filter** 
* From the **#Field** drop-down, choose sheetName
* From the **Operator** drop-down, select Equals
* Select the **Value** box and type ‘Mandarin’
8. Select **Add** -->   **Filter** 
* From the **#Field** drop-down, choose #role
* From the **Operator** drop-down, select Equals
* Select the **Value** box and type ‘$role’

**The UI now has a layout, but it doesn’t do everything it needs to. The next step is to program actions into the design.**

### **Step Four: Add Actions.**

1. Go to the [**Actions**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions) tab
2. Select **Add** --> **Action**
- In the **Origin** box, type hp
- In the **Conditions** box, type label = ‘Mandarin’
- In the **State** box, type $tabControl
- For **New value**, type ‘lower’
3. Select **Add** --> **Action** 
* In the **Origin** box, type Mandarin
* In the **Conditions** box, type label = ‘English
* In the **State** box, type $tabControl
* For **New value**, type ‘home’

4. Select **Add** --> **Action** 
* In the **Origin** box, type Mandarin
* Leave the **Conditions** box empty
* In the **State** box, type $Display
* In the **New value**, type add_word(#display)
* _With the above Action highlighted,_ select **Add** --> **Update**
* In the **State** box, type $toSay
* For **New value**, type add_word(#display)

**The UI now toggles between English and Mandarin but does not have the speech programmed.**

**Step Five: Program Speech.**
1. Go to [**Layout**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Layout) tab
2. Click on [Speech](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Speech)
3. In the Voice dropdown box, scroll and select Yu-Shu (Mandarin voice). 
> Note: Your machine may have a different selection of voices depending on what is already downloaded and available 

You did it! You created a core board that toggles between two languages in OS-DPI. [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!

# Destination: Keyboard

<img width="367" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/85e53525-1d36-484c-870c-71fda51f43a1">


**To create this keyboard, you’ll first need to upload the [spreadsheet](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Using-Spreadsheets) where the data for this UI is maintained.** 

1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new) 
2. **File** --> **Load Sheet** 
3. Select _keyboard.xlsx_ from the OS-DPI_Maker_Day_Resources.zip [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0). 


**The letters, punctuation, and list of words to be used for prediction have now been loaded into the system, now let’s design the UI to display this content.**


4. Go to [**Layout**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Layout) tab 
5. Select **Add** --> [**Stack**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Stack)
6. _With the **Stack** highlighted_, select **Add** --> **Display** 
7. Adjust the **Scale** to 0.3 
8. _With **Stack** highlighted_, select **Add** --> **Grid** 
9. Select the **Name** box and change the name to **predict** 


**The loaded letters and punctation should display in your UI. Next, we’ll add another grid to display the prediction content.** 

 
10. _With **Stack** highlighted,_ select **Add** --> **Grid**

11. Select the **Name** box and change the name to **kb** (for _keyboard_) 


**You’ll notice that the letters and punctation is showing up for both grids. We need to further define the grids using a “Filter” to indicate which content should be presented in each grid.**


12. Select the **predict grid**
13. Select **Add** --> **Filter**  
* From the **#Field** drop-down, choose **#sheetName**
* From the **Operator** drop-down, select **Equals** 
* Select the **Value** box and type **‘predict’**
14. Select **Add** --> **Filter** 
* From the **#Field** drop-down, choose **#label**
* From the **Operator** drop-down, choose **Starts with**
* Select the **Value** box and type **$prefix** 
15. Select the **Fill items** checkbox.  
16. Adjust the **Rows** to 1 and **Columns** to 5  
17. Adjust the **Scale** to 0.20 
18. Select the **kb grid**  
19. Select **Add** --> **Filter**  
* From the **#Field** drop-down, choose **#sheetName**
* From the **Operator** drop-down, select **Equals** 
* Select the **Value** box and type **‘kb’** 
20. Select **Add** --> **Filter** 
* From the **Field** Drop-down, choose **#case** 
* From the **Operator** drop-down, choose **equals** 
* Select the **Value** box and type **$case** 


**Next, let’s add a SPACE button.** 

 
21. Select **Page** in the **Layout** tab 

22. Select **Add** --> [**Button**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Button) 

23. Open the Button **options** 

24. Change the **label** to SPACE 

25. Change the **Name** to SPACE 

26. Choose **Background** and change to Pinkish Gray 

27. Adjust the **scale** to 0.2 


**OK, content has been loaded, the Layout is set, now that’s make it work by programming the Actions.** 


28. Go to the [**Actions**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions) tab 
29. Select **Add** --> **Action** 
* In the **Origin** box, type **init** 
* In the **State** box, type **$case** 
* For **New value**, type **‘lower’** 
30. Select **Add** --> **Update** 
* In the **State** box, type **$prefix** 
* For **New value,** type **‘’** 


**The above steps initiate the UI to load with the lower case keyboard and set the prefix state to empty.**  


31. Go to the [**Actions**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions) tab 
32. Select **Add** --> **Action** 
* In the **Origin** box, type **SPACE** 
* In the **State** box, type **$Display** 
* In the **New Value box**, type **add_letter (‘ ’)** 
33. Select **Add** --> **Update** 
* In the **State** box, type **$prefix** 
* In the **New Value** box, type **‘’** 


**You have programmed the SPACE button to add a space and reset the prediction buttons by setting the prefix state to empty. Next let’s make the Shift button toggle between Upper and Lower case.**


34. Select **Add** --> **Action** 
* In the **Origin** box, type **kb** 
* In the **Conditions** box, type **#label=’SHIFT’** 
* In the **State** box, type **$case** 
* For the **New Value** box, type **#newcase** 
35. Select **Add** --> **Action** 
* In the **Origin** box, type **kb** 
* In the **Conditions** box, type **#label=’Speak’** 
* In the **State** box, type **$Speak** 
* For the **New Value** box, type **$Display** 
36. Select **Add** --> **Action** 
* In the **Origin** box, type **kb** 
* In the **Conditions** box, type **#label=’Clear’** 
* In the **State** box, type **$Display** 
* In the **New Value** box, type **‘’** 
37. Select **Add** --> **Update**
* In the **State** box, type **$prefix** 
* In the **New Value* box, type **‘’** 
38. Select **Add** --> **Action** 
* In the **Origin** box, type **kb** 
* In the **Conditions** box, type **#label=’Delete’**
* In the **State** box, type **$Display** 
* In the **New Value** box, type **replace_last_letter (‘’)** 
39. Select **Add** --> **Action** 
* In the **Origin** box, type **kb** 
* In the **Conditions** box, type **#label=’Delete’** 
* In the **State** box, type **$prefix** 
* In the **New Value** box, type **replace_last_letter (‘’)** 
40. Select **Add** --> **Action**  
* In the **Origin** box, type **kb** 
* In the **State** box, type **$Display** 
* In the **New Value** box, type **add_letter (#label)**
41. Select **Add** --> **Action**  
* In the **Origin** box, type **kb** 
* In the **State** box, type **$prefix** 
* In the **New Value** box, type **add_letter (‘#label)** 
42. Select **Add** --> **Action** 
* In the **Origin** box, type **predict**  
* In the **State** box, type **$Display** 
* In the **New Value** box, type **replace_last(#label + ‘ ‘)** 
43. Select **Add** --> **Action** 
* In the **Origin** box, type **predict** 
* In the **State** box, type **$prefix** 
* In the **New Value** box, type **‘’** 
  
**Use the screenshot below to help you fill in the Actions, or to double-check your work.**

<img width="558" alt="Screenshot 2024-01-18 at 1 57 27 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/b060a591-60a6-4082-85a7-8bf9f312f9b8">



_**You did it! You created a keyboard in OS-DPI. Nice work! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

# Destination- Group Scanning

<img width="520" alt="Screenshot 2024-01-22 at 3 26 46 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/65a4c41b-472c-43bc-b449-d6807bfb2696">

**This AAC journey will take you through setting up a group scanning pattern for the static universal core board example.**
 
**The scanning pattern will be by group, then row, then linear. The groups are defined in the [spreadsheet](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Using-Spreadsheets) data.**

### **Step One: Upload the static universal core board UI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new)
1. **File** --> **Import**
1. Select _4 group scan.osdpi_ from the OS-DPI_Maker_Day_Resources [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)

### **Step Two: Open the spreadsheet.**
1. Open the sheet _Static_universal_core_group_scan.xlsx_ within the OS-DPI_Maker_Day_Resources [folder](https://www.dropbox.com/s/dqwxkbavhbktnv3/OS-DPI_Maker_Day_Resources.zip?dl=0)

**Open the spreadsheet and you will see how the data for this UI are arranged:**
- Group 1 includes the words and symbols in rows 1-3 and columns 1-3
- Group 2 includes the words and symbols in row 1-3, columns 4-6
- Group 3 includes the words and symbols in rows 4-6, columns 1-3
- Group 4 includes the words and symbols in rows 4-6, columns 4-6.

### **Step Three: Setting the scan pattern.**
1. Go to the [**Patterns**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Patterns) tab
1. Select **File** --> **Add Pattern**
1. **Name** the pattern,** 4 group scan** 
1. Set the **Cue** to **yellow overlay**
1. Select **Add** --> **Group**
1. **Name** the group, **4 group**
1. Select **Add** --> **Selector**
1. Select **Add** --> **Group By**
1. Choose **#group**
1. Set the **Cue** to **red overlay**
1. Select **Add** --> **Order By**
1. Choose **#group**

### **Step Four: Setting the scanning method.**
1. Select **Add** --> **Method**
1. Name the method, 2 step scan
1. Select the Active box.
1. Set the Pattern to 4 group scan

**Next, we’ll set the keyboard keys to function as the selectors (or switches) for our 2-step scanning.**

### **Step Five: Set keyboard keys.**

1. Select **Add** --> **Key Handler**
1. Select **Key Up** (to indicate the key will be activated when it is released versus when it is first pressed).
1. Select **Add** --> **Key Condition**
1. In the **Keys** box, press **Enter/Return** on your keyboard to edit
1. Select the **right arrow key** on your keyboard. This key will be used as the step 1 selector. 
1. Select **Add** --> **Response**
1. Choose **next**
1. Select **Add** --> **Key Handler**
1. Select **Key Up** (to indicate the key will be activated when it is released versus when it is first pressed).
1. Select **Add** --> **Key Condition**
1. In the **Keys** box, press **Enter/Return** on your keyboard to edit
1. Select the **Space bar** on your keyboard. This key will be used as the step 2 selector. 
1. Select **Add** --> **Response**
1. Choose **activate**

**Test out the scan pattern and using the right arrow to move to the next, and the space bar 
to activate.**

_**You did it! You set up a group scanning pattern on a static board in OS-DPI. Nice work! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_
