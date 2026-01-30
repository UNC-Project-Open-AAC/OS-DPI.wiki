**<p align="center">Welcome to Choose Your Own AAC Adventure!</p>**

Join us as we promote Makers' interactions with the open-source AAC research design/development platform called the Open-Source Design and Programmer Interface [(OS-DPI)](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/About-Project-Open), situated for use within an inclusive design community. 

Everything you need to Choose Your Own AAC Adventure is here, whether you choose to start from scratch or work from an existing user interface (UI) design listed below.  Also, all aspects of the OS-DPI are available on our public [repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) in GitHub for you to refer to any time after Maker Day.

_**Have an idea for a novel UI? [Post](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas) and share it with the larger community!**_

# **Getting Started**

### 1. **Download the Maker Day 2026 folder [here.](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)**
This folder contains all the resources that you will need to create each of the four UI destinations (i.e. spreadsheet and media). We’ve also included the completed UIs as .osdpi files so that you can skip ahead to the end of the adventure and realize the final destination. Or, you may choose to open a completed UI and start there.



### 2. **Pick your destination.**

- [Visual scene display](#destination--visual-scene-display)
- [Static universal core board](#destination--static-universal-core-board)
- [English-Mandarin core board](#destination--english-mandarin-core-board)
- [Keyboard](#destination--keyboard)
- [Group Scanning](#destination--group-scanning)
- [Core Board with Image Upload and Keyword Prediction](#destination--core-board-with-image-upload-and-keyword-prediction)

### 3. **Optional Step: Create a [Github](https://github.com/) account.**
- Join the OS-DPI [Repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) by signing up for a Github account is optional for Maker Day, but having one will allow you to be able to interact with this inclusive community by creating discussion posts, commenting on other projects, asking for help with a design, etc.

### 4. **Begin adventuring!**  


# Destination- Visual scene display

<img width="337" alt="bedroom_VSD" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/278462e6-0115-42aa-8d91-0d9176ba9782">

### **Step 1: Open a new OS-DPI [window.](https://unc-project-open-aac.github.io/OS-DPI/#new)**

### **Step 2: Upload the spreadsheet for the VSD UI.**
- **File** --> **Load sheet**
- Select _bedroom_VSD.xslx_ file from Maker_Day_2026.zip [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

### **Step 3: Upload the content (media).**
- **File** --> **Load** **media**
- Select the images for the UI within the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

### **Step 4: Create VSD in Layout.**
1. Click on the **Layout** tab
2. Select **Add** --> **Stack**
3. Select **Add** --> **VSD**
4. The image and the hotspots should now appear on the left side of the OS-DPI window 

### **Step 5: Add Speech.**
1. Select the **Actions** tab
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

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 

# Destination- Static universal core board

<img width="620" alt="static core board" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/06c05228-33fb-482c-b45d-e1f1d6063e14">

### **Step 1: Open a new OS-DPI [window.](https://unc-project-open-aac.github.io/OS-DPI/#new)**

To create this core board, you’ll first need to upload the spreadsheet where the data is maintained and the content/media (the symbols).

### **Step 2: Upload the spreadsheet for the UI.**
1. **File** --> **Load sheet**
2. Select _Static_Universal_Core.xlsx_ from Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)--> Open

### **Step 3: Load Content (media).**
1. Select **File** --> **Load Media**
2. Select _ARASAAC_Open_Source_ from Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing) --> select all files --> Open

The words and the symbols needed for this UI have been loaded into the system, (even though you do not _see_ any changes occur yet). Now let’s design the page to display this content.

### **Step 4: Design the page.**
1. Go to **Layout** tab
2. Select **Add** --> **Grid** 

The loaded words and symbols should display in your UI. Now let’s program an action to speak when each button is selected.

### **Step 5: Program a speak action.**
1. Go to **Actions** tab 
2. Select **Add** --> **Action**
3. Go to **Origin** box --> type **grid**
4. Go to **State** box --> type **$Speak**
5. Go to **New value** box --> type **#label**
 

_**That’s it! Great work, you’ve created a simple, 36 location UI, that speaks. [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 


# Destination- English-Mandarin core board

<img width="831" height="379" alt="image" src="https://github.com/user-attachments/assets/23f4a2fa-27b1-44b9-b6ef-a1bb63d76c68" />

Embarking on this AAC adventure will take you through the steps to create a core board that toggles between English and Mandarin. The completed core board is provided for you. Your challenge is to make it toggle between English and Mandarin.

### **Step One: Upload the English-Mandarin UI in OS-DPI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new).
2. **File** —> **Import File** 
3. Select _English_Mandarin_grid_demo.zip_ from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing).

**You should now see the core board, complete with symbols, on the left side of the screen. The next step is to edit the spreadsheet where the data is managed to create a new button to toggle between English and Mandarin symbols.**

### **Step Two: Edit the spreadsheet.**
4. Open the sheet English-Mandarin_grid_demol.xlsx within the OS-DPI_Maker_Day_Resources folder. 
5. In the sheet labeled _Home_, type ‘Mandarin’ in the cell at row 52/column E.  
6. In the _Mandarin_ sheet, type ‘English’ into the spreadsheet in row 52/column E. 
7. Save the sheet. 
8. In the OS-DPI window, select **File** --> **Reload/Load Sheet**

**The Mandarin toggle button now appears in the bottom left corner of the UI grid.**


**Optional Step: Explore Google Sheet Translation.**
You can translate the entire column in sheet _Home_ using the [Google Translate function](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/240), and copy and paste the translated content to sheet _Mandarin_.  

>  Note: In this demo, the layout and actions are pre-configured. Today’s activity focuses on experiencing how layouts, tabs, and actions work together to support building a toggle button between two language pages.

### **Step Three: Check the Mandarin Tab & Grid (No Setup Needed)**
1. Go to **Layout** tab
2. Look for **Tab Control tabs** (listed under Display)
3. Look for **Tab Mandarin**  
4. Check that **Grid Mandarin** appears inside **Tab Mandarin**

<img width="654" height="356" alt="image" src="https://github.com/user-attachments/assets/cad3441e-aae1-4e79-9e79-260380ad9758" />

**The UI now has a layout, but it doesn’t do everything it needs to. The next step is to program actions into the design.**

### **Step Four: Check the Actions (No Setup Needed).**
1. Go to the **Actions** tab
2. Check out these three actions in the screenshot that make the toggle function work. 
<img width="942" height="211" alt="image" src="https://github.com/user-attachments/assets/89324796-9972-4069-b382-91cc6772b513" />

**The UI now toggles between English and Mandarin!**

**Optional Step: Program Speech.**
1. Go to **Layout** tab
2. Click on **Speech**
3. In the Voice dropdown box, scroll and select Mandarin voice. 

### **Step Five: Try the Language Switching Actions (User Mode)**
1. From the Home (English) screen, find the Mandarin button
2. Tap the Mandarin button
3. Observe the screen switches to the Mandarin tab
4. Now find the English button
5. Tap it to go back

**You just experienced how tabswitching works.**

_**You did it! You created a core board that toggles between two languages in OS-DPI. [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 


# Destination- Keyboard

<img width="500" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/85e53525-1d36-484c-870c-71fda51f43a1">

**The keyboard layout is already prepared. Your challenge is to add the prediction row and make word prediction appear during typing.** 

### **Step One: Upload the keyboard UI in OS-DPI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new) 
2. **File** --> **Import File** 
3. Select _keyboard_demo_ from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing). 


**The letters, punctuation, and list of words to be used for prediction have now been loaded into the system, now let’s design the UI to display the prediction tab.**

### **Step Two: Add the prediction grid.**

1. Go to **Layout** tab 
2. _With **Stack** highlighted_, select **Add** --> **Grid** 
3. Select the **Name** box and change the name to **predict** 

**We need to further define the grids using a “Filter” to indicate which content should be presented in each grid.**

4. Select the **Grid predict**
5. Select **Add** --> **Filter**  
* From the **#Field** drop-down, choose **#sheetName**
* From the **Operator** drop-down, select **Equals** 
* Select the **Value** box and type **‘predict’**
6. Select **Add** --> **Filter** 
* From the **#Field** drop-down, choose **#label**
* From the **Operator** drop-down, choose **Starts with**
* Select the **Value** box and type **$prefix** 
7. Select the **Fill items** checkbox.  
8. Adjust the **Rows** to 1 and **Columns** to 5  
9. Adjust the **Scale** to 0.20 
10. _With **Grid predict** highlighted_, select **Edit** --> **Move up**
<img width="896" height="342" alt="image" src="https://github.com/user-attachments/assets/329708f3-dccc-4074-ae77-50b65d5dd669" />


**OK, content has been loaded, the Layout is set, now let’s check the Actions to ensure the prediction function is working.** 


### **Step Three: Check the Actions (No Editing Needed)**
1. Go to the **Actions** tab 
2. Check out the action related to **predict**

<img width="949" height="112" alt="image" src="https://github.com/user-attachments/assets/8b37e7a2-e5c3-4c95-8759-1ad3b248c05b" />


### **Step Four: Try the Prediction Tab (User Mode)**
1. Switch to User Mode
2. Type or select a few letters
3. Observe: Word predictions appear in the prediction grid
4. Tap a predicted word


_**You did it! You created a keyboard in OS-DPI. Nice work! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 



# Destination- Group Scanning

<img width="520" alt="Screenshot 2024-01-22 at 3 26 46 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/65a4c41b-472c-43bc-b449-d6807bfb2696">

**This AAC journey will take you through setting up a group scanning pattern for the static universal core board example.**
 
**The scanning pattern will be by group, then row, then linear. The groups are defined in the spreadsheet data.**

### **Step One: Upload the static universal core board UI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new)
1. **File** --> **Import File**
1. Select _4 group scan_demo.zip_ from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

### **Step Two: Check the spreadsheet.**
1. Open the sheet _Static_universal_core_group_scan.xlsx_ within the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

**Open the spreadsheet and you will see how the data for this UI are arranged:**
- Group 1 includes the words and symbols in rows 1-3 and columns 1-3
- Group 2 includes the words and symbols in row 1-3, columns 4-6
- Group 3 includes the words and symbols in rows 4-6, columns 1-3
- Group 4 includes the words and symbols in rows 4-6, columns 4-6.

### **Step Three: Setting the scan pattern.**
1. Go to the **Patterns** tab
2. Select **File** --> **Add Pattern**
3. **Name** the pattern,** 4 group scan** 
4. Set the **Cue** to **yellow overlay**
5. Select **Add** --> **Group**
6. **Name** the group, **4 group**
7. Select **Add** --> **Selector**
8. Select **Add** --> **Group By**
9. Choose **#group**
10. Set the **Cue** to **red overlay**
11. Select **Add** --> **Order By**
12. Choose **#group**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d7d87772-2e6f-4474-9410-e59ec23f799e" />


### **Step Four: Check the scanning method (No Editing Needed).**
1. Go to the **Methods** tab
2. Check the method, 2 step scan

**We set the keyboard keys to function as the selectors (or switches) for our 2-step scanning.**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/93ad025e-a3c7-4117-85c8-9bb072023237" />

**Test out the scan pattern and using the right arrow to move to the next, and the space bar 
to activate.**

_**You did it! You set up a group scanning pattern on a static board in OS-DPI. Nice work! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 



# Destination- Core Board with Image Upload and Keyword Prediction

<img width="900" alt="image" src="https://github.com/user-attachments/assets/be164db5-b39e-413d-a71d-60f03b8e5a7e" />

**This AAC journey will take you through adding AI plugin functions to a static core word board.**

### **Step One: Upload the static universal core board UI.**
1. Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new)
2. **File** --> **Import File**
3. Select _Static_Universal_Core.zip_ from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

### **Step Two: Load plugin AI.**
1. **File** --> **Load Plugin**
2. Select _isolate-image-keyword.osdpi_ from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)

### **Step Three: Edit layout.**
1. Go to the **Layout** tab.
2. Click on **Display** that is below **Speech**, and you will see the display window in the user interface highlighted
3. With **Display** highlighted, click **Edit** --> **Delete**
**Adjust the scale of the image and prediction grids**
<img width="800" alt="image" src="https://github.com/user-attachments/assets/27934289-7c8a-4c85-bd43-23ca1a303d9c" />
4. Click on **Grid image-db**, and adjust the scale to 0.5.
5. Click on **Grid image-keyword-prediction**, and adjust the scale to 0.1.

**Now the display looks good!**

### **Step Four: Upload images.**
1. **File** --> **Load Media**
2. Select images (airport.jpg, birthday.jpg, pumpkin.jpg) from the Maker_Day_2026 [folder](https://drive.google.com/drive/folders/11Pqw1OcUTNO3_PyfeBZoAcyzc0jMFB_0?usp=sharing)
<img width="600" alt="image" src="https://github.com/user-attachments/assets/892be295-0272-496c-ace7-e6fe37902f79" />

### **Step Five: Update the sheet to display the uploaded image on the Frontend**
1. **File** --> **Save Sheet**
2. Add the image name along with its file extension (.jpg/.png) to the symbol column in the **image-db** spreadsheet.
<img width="500" alt="image" src="https://github.com/user-attachments/assets/45c2af3b-c091-4228-9ff0-76f22fd5f5e9" />
3. Save the updated sheet.
4. Load the updated sheet. **File** --> **Load Sheet**

### **Step Six: Connect to the AI backend.**
1. Click the **Methods** tab.
2. Select **socket** from the left panel.
3. In the URL field under **Socket Handler**, paste: https://shades-kurt-terry-alpha.trycloudflare.com/.
4. Make sure **Active** is checked.
<img width="900" alt="image" src="https://github.com/user-attachments/assets/a846a19f-58a7-48ff-885a-3513e33c767d" />


### **Step Seven: Try the image and keyword prediction (User mode).**
1. Switch to User Mode
2. Click on the uploaded image and wait for 2-3 seconds
3. Select a predicted keyword

_**You did it! You’ve successfully added AI plugin features to your core board. Nice work! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

_**Have an idea for new AAC features? Share your ideas on our [Ideas page](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas)!**_ 
