**<p align="center">Welcome to Choose Your Own AAC Adventure!</p>**

Join us as we promote Makers' interactions with the open-source AAC research design/development platform called the Open-Source Design and Programmer Interface (OS-DPI), situated for use within an inclusive design community. 
Everything you need to Choose Your Own AAC Adventure is here, whether you choose to start from scratch or work from an existing user interface (UI) design listed below.  Also, all aspects of the OS-DPI are available on our public [repository](https://github.com/UNC-Project-Open-AAC/OS-DPI) in GitHub for you to refer to any time after Maker Day.

# **Getting Started**

1. **Download the Maker Day folder (insert link to zip).**

2. **Pick your destination.**

- [Visual scene display](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day/_edit#final-destination-visual-scene-display)
- [Static universal core board](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Maker-Day-at-ATIA-2024/_edit#final-destination-static-universal-core-board)
- [Mandarin/English core board]
- [Uppercase/lowercase keyboard]

3. **Optional Step: Create a [Github](https://github.com/) account** and join the OS-DPI [Repository](https://github.com/UNC-Project-Open-AAC/OS-DPI). Signing up for a Github account is optional for Maker Day, but having one will allow you to be able to interact with this inclusive community by creating discussion posts, commenting on other projects, asking for help with a design, etc.

4. **Open a new OS-DPI [window](https://unc-project-open-aac.github.io/OS-DPI/#new).**

5. **Upload the sheet for your chosen UI.**
- File --> Import
- Select .xslx file from Maker Day_assets.zip folder

6. **Upload the content (media).**
- File --> Load media
- Select the images for the UI within the Maker Day_assets.zip folder
- Note: the Upper/Lowercase keyboard UI does not have any media

7. **Begin adventuring!** Follow along with the directions for your adventure below. 

# Final Destination: Visual scene display

**Step 1: Create VSD in Layout**
1. Click on the Layout tab
2. Click on Add --> Stack
3. Click Add again --> VSD
4. The image and the hotspots should now appear on the left side of the OS-DPI window (see below). 

<img width="818" alt="Screenshot 2024-01-09 at 9 43 25 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/8fd8855e-80dd-4f02-8a56-2809e4df0aff">

**Step 2: Add Speech**
1. Select the Actions tab
2. Add --> Action
3. Fill out the boxes in this way:
- under Origin, enter _vsd_
- leave Conditions blank
- under State, enter _$speak_
- under New Value, enter _#speak_
4. Check to see that the speech is working by clicking on any hotspot within the VSD.
<img width="798" alt="Screenshot 2024-01-09 at 10 57 51 AM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/0eda407b-ca11-4acb-805c-880771d4f5c2">

**Optional Step: Change the voice**
1. Click on Layout
2. Click on the dropdown Speech
3. A box will open and you can select from any voices available on your machine. 
Want a voice that's not currently available? **Bonus Adventure:** See if you can problem solve this step before asking a Project Open team member for assistance!

**Step 3: Check to be sure the UI is functioning properly**
1. On your keyboard, hold Option + D so that the UI fills the screen.
2. The same command (option + D) will close the full screen and return to the designer interface. 

**Step 4: Add a new hotspot**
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
8. To sync the changes to the sheet with the OS-DPI file, select File --> Reload sheet
9. The hotspot should now appear over the garland. If you want to change the location of the hotspot, continue adjusting the x,y coordinates in the sheet. After any changes, save the sheet and reload it within the design.
10. Check to be sure the hotspots are working by clicking on any hotspot.

# Final Destination: Static universal core board

# Final Destination: Upper/lowercase keyboard

# Final Destination: Mandarin/English core board
