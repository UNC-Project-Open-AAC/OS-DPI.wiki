**Welcome to Choose Your Own AAC Adventure!**

Join us as we promote Makers' interactions with the open-source AAC research design/development platform called the Open-Source Design and Programmer Interface (OS-DPI), situated for use within an inclusive design community. All aspects of the OS-DPI are available on our public [repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) in GitHub.

Everything you need to Choose Your Own AAC Adventure is here, whether you choose to start from scratch or working from an existing user interface (UI) design listed below.

**Choose Your Own AAC Adventure**

1. [Visual scene display](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day/_edit#final-destination-visual-scene-display)
2. Static universal core board
3. Mandarin/English core board
4. Uppercase/lowercase keyboard

# Final Destination: Visual scene display

**Step 1: Open a new OS-DPI file in Browser (Chrome is recommended)**
1. [New file](https://unc-project-open-aac.github.io/OS-DPI/#new)
2. Upload OS-DPI File. 
   a. File --> Import
   b. Select file _bedroom_vsd.osdpi_ from desktop

<img width="258" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/53e8fb7f-ff74-4564-949e-8928db9f92ca">

**Step 2: Download the sheet for OS-DPI File/UI**
1. File --> Save sheet
2. Sheet will automatically save to downloads as an Excel file.

<img width="251" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/552c19bd-4950-497a-9780-113cec890c2b">

**Step 3: Open new OS-DPI file/UI and load sheet**
1. File --> New
2. In the new window File --> Load sheet
3. Locate and select downloaded sheet.

<img width="393" alt="Screenshot 2024-01-09 at 9 34 05 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/3bbff5ae-fca2-41b9-a6c8-efa69c8c3145">

**Step 4: Load Image**
1. File --> Load Media
2. Select _bedroom.png_ from desktop.

<img width="302" alt="Screenshot 2024-01-09 at 9 35 24 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/3922be9b-1547-4c71-a957-c7687347e81f">

3. Check to see that the image loaded by clicking on Content tab. 

<img width="817" alt="Screenshot 2024-01-09 at 9 36 01 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/7e72b0f8-c726-46f2-b420-8b078335c2c4">

**Step 5: Create VSD in Layout**
1. Click on the Layout tab
2. Click on Add --> Stack
3. Click Add again --> VSD

<img width="395" alt="Screenshot 2024-01-09 at 9 39 50 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/2eaff4f6-24d6-4771-acf0-07dfe7385c0d">

4. The image and the hotspots should now appear on the left side of the OS-DPI window (see below). 

<img width="818" alt="Screenshot 2024-01-09 at 9 43 25 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/8fd8855e-80dd-4f02-8a56-2809e4df0aff">

**Step 6: Add Speech**
1. Select the Actions tab
2. Add --> Action

<img width="324" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/6ccece09-c056-4772-b139-e5f2c4ced1bd">

3. Fill out the boxes in this way:
- under Origin, enter _vsd_
- leave Conditions blank
- under State, enter _$speak_
- under New Value, enter _#speak_

<img width="798" alt="Screenshot 2024-01-09 at 10 57 51 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/0eda407b-ca11-4acb-805c-880771d4f5c2">

4. Check to see that the speech is working by clicking on any hotspot within the VSD.

**Optional Step: Change the voice**
1. Click on Layout
2. Click on the dropdown Speech
3. A box will open and you can select from any voices available on your machine. Want a voice that's not currently available? **Bonus Adventure:** See if you can problem solve this step before asking a Project Open team member for assistance!

<img width="737" alt="Screenshot 2024-01-09 at 11 03 43 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/ecbd4313-357a-41e6-82ab-586512117625">

**Step 7: Check to be sure the UI is functioning properly**
1. On your keyboard, hold Option + D so that the UI fills the screen.
2. The same command (option + D) will close the full screen and return to the designer interface. 

**Step 8: Add a new hotspot**
1. Return to the UI sheet you downloaded. Notice that there is a text for a hotspot but it is not appearing in the user interface. (The garland is rainbow!) This is because it still needs coordinates to be declared. 
2. To add the hot spot you need:
a. x and y coordinates for the position of the upper left hand corner of the box 
b. The width and length of the box
3. Let’s add the hot spot over the garland on the wall. 
a. To find the x and y coordinates hover the cursor over the spot where you want the upper left hand corner of the box to begin. You will see the x and y coordinates change in the upper left hand corner of screen as you move your cursor. When you have the cursor where you want to start mark those coordinates in the spreadsheet. 

<img width="756" alt="Screenshot 2024-01-09 at 11 11 00 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/b7c4fee7-8ae4-46af-af67-e5c09a9ce379">

<img width="812" alt="Screenshot 2024-01-09 at 11 11 12 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/e3a16a2b-e6f8-41e7-bcad-a60f889dbef1">

4. To figure out width (w) move your cursor across screen until you are at the point where you want your hotspot to end. Note the X coordinate. Subtract the x coordinate in your spread sheet from this number and enter in spreadsheet under w. 
5. To figure out height (h) repeat above but find the spot where you want the lower right corner of the hot spot to be. Now subtract y coordinate in spreadsheet from the y coordinate of your cursor and enter into the h column on spreadsheet. 
6. Save the sheet.
7. Return to OS-DPI file in the browser.
8. To sync the changes to the sheet with the OS-DPI file, select File --> Reload sheet.

<img width="460" alt="Screenshot 2024-01-09 at 11 17 08 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/981823f9-a3c7-44b4-b155-eb70a502e493">

9. The hotspot should now appear over the garland. If you want to change the location of the hotspot, continue adjusting the x,y coordinates in the sheet. After any changes, save the sheet and reload it within the design.

<img width="644" alt="Screenshot 2024-01-09 at 11 17 30 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/8b6d7538-6f66-4b52-af12-c7fce50850e2">

10. Check to be sure the hotspots are working by clicking on any hotspot.

# Final Destination: Static universal core board

# Final Destination: Upper/lowercase keyboard

# Final Destination: Mandarin/English core board
