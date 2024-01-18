**<p align="center">Welcome to Choose Your Own AAC Adventure!</p>**

Join us as we promote Makers' interactions with the open-source AAC research design/development platform called the Open-Source Design and Programmer Interface [(OS-DPI)](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/About-Project-Open), situated for use within an inclusive design community. 

Everything you need to Choose Your Own AAC Adventure is here, whether you choose to start from scratch or work from an existing user interface (UI) design listed below.  Also, all aspects of the OS-DPI are available on our public [repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) in GitHub for you to refer to any time after Maker Day.

_**Have an idea for a novel UI? [Post](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/ideas) and share it with the larger community!**_

# **Getting Started**

1. **Download the Maker Day folder [here](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/239).**
This folder contains all the pieces that you will need to create each of the four UI destinations (i.e. excel sheet and media). We’ve also included the completed UIs as .osdpi files so that you can skip ahead to the end of the adventure and realize the final destination. Or, you may choose to open a completed UI and start there.



2. **Pick your destination.**

- [Visual scene display](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-visual-scene-display)
- [Static universal core board](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-static-universal-core-board)
- [Mandarin/English core board](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-mandarinenglish-core-board)
- [Keyboard](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024#destination-keyboard)

3. **Optional Step: Create a [Github](https://github.com/) account** and join the OS-DPI [Repository](https://github.com/UNC-Project-Open-AAC/OS-DPI). Signing up for a Github account is optional for Maker Day, but having one will allow you to be able to interact with this inclusive community by creating discussion posts, commenting on other projects, asking for help with a design, etc.

4. **Begin adventuring!** Follow along with the directions for your adventure below. 

# Destination: Visual scene display


**Step 1: Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new).**

**Step 2: Upload the sheet for the VSD UI**
- File --> Import
- Select _bedroom_VSD.xslx_ file from OS-DPI_Maker_Day_Resources.zip [folder](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/239)

**Step 3: Upload the content (media)**
- File --> Load media
- Select the images for the UI within the OS-DPI_Maker_Day_Resources.zip [folder](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/239)

**Step 4: Create VSD in Layout**
1. Click on the Layout tab
2. Click on Add --> Stack
3. Click Add again --> VSD
4. The image and the hotspots should now appear on the left side of the OS-DPI window (see below). 

**Step 5: Add Speech**
1. Select the Actions tab
2. Add --> Action
3. Fill out the boxes in this way:
- under Origin, type _vsd_
- leave Conditions blank
- under State, type _$speak_
- under New Value, type _#speak_
4. Check to see that the speech is working by clicking on any hotspot within the VSD.

**Optional Step: Change the voice**
1. Click on Layout
2. Click on the dropdown Speech
3. A box will open and you can select from any voices available on your machine. 
Want a voice that's not currently available? **Bonus Adventure:** See if you can problem solve this step before asking a Project Open team member for assistance!

**Step 6: Check to be sure the UI is functioning properly**
1. On your keyboard, hold option + D so that the UI fills the screen.
2. The same command (option + D) will close the full screen and return to the designer interface. 

**Step 7: Add a new hotspot**
1. Return to the UI sheet. Notice that there is a text for a hotspot but it is not appearing in the user interface. (The garland is rainbow!) This is because it still needs coordinates to be declared. 
2. To add the hot spot you need:
- x and y coordinates for the position of the upper left corner of the box 
- The width and length of the box

3. Let’s add the hot spot over the garland on the wall. 
- To find the x and y coordinates hover the cursor where you want the left corner of the box to begin. You will see the x and y coordinates change in the upper left corner of screen as you move your cursor. 
- When you have the cursor where you want to start, mark those coordinates in the sheet. 

<img width="756" alt="Screenshot 2024-01-09 at 11 11 00 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/b7c4fee7-8ae4-46af-af67-e5c09a9ce379">

4. To figure out width (w) move your cursor across screen until you are at the point where you want your hotspot to end. 
- Note the X coordinate. 
- Subtract the x coordinate in the sheet from this number. 
- Enter in sheet under w. 

5. To figure out height (h) repeat the previous step, find the location where you want the lower right corner of the hot spot to be. 
- Subtract y coordinate in sheet from the y coordinate of your cursor.
- Enter into the h column on the sheet. 

<img width="812" alt="Screenshot 2024-01-09 at 11 11 12 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/e3a16a2b-e6f8-41e7-bcad-a60f889dbef1">

**Step 8: Sync the changes in the sheet with the UI**
- Save the sheet.
- Return to OS-DPI file in the browser.
- Select File --> Reload sheet

_**Congratulations! You made it to the VSD destination! [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work with the larger community!**_ 

# Destination: Static universal core board

To create this core board, you’ll first need to upload the excel sheet where the data is maintained and the content/media (the symbols).

**Step 1: Open a new OS-DPI window**

**Step 2: Upload the sheet for the UI**
1. File --> Load sheet
2. Select _Static_Universal_Core.xlsx_ from OS-DPI_Maker_Day_Resources.zip [folder](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/239)--> Open

**Step 3: Load Content (media)**
1. Select File --> Load Media 
2. Select _ARASAAC_Open_Source_ from OS-DPI_Maker_Day_Resources.zip [folder](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/239) --> select all files --> Open

The words and the symbols needed for this UI have been loaded into the system,(even though you do not _see_ any changes occur yet). Now let’s design the page to display this content.

**Step 4: Design the page**
1. Go to Layout tab
2. Select Add --> Grid 
 
The loaded words and symbols should display in your UI. Now let’s program an action to speak when each button is selected.

**Step 5: Program a speak action**
1. Go to Actions tab 
2. Select Add --> Action
3. Go to Origin box --> type _‘grid’_
4. Go to State box --> type _$Speak_
5. Go to New value box --> type _#label_
 

_**That’s it! Great work, you’ve created a simple, 36 location UI, that speaks. [Show off](https://github.com/UNC-Project-Open-AAC/OS-DPI/discussions/categories/show-and-tell) your work in GitHub!**_

# Destination: Mandarin/English core board

# Destination: Keyboard
