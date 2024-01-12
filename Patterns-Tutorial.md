## Simple Patterns Tutorial

**There are countless ways to simulate scanning patterns in OS-DPI. Here are step-by-step directions to get you started with a few sample scanning patterns.**

First, decide how you want the scanning pattern to operate.
Examples: 
1. Every button on the screen gets scanned linearly.
2. Scanning occurs row by row.
3. Scanning occurs column by column. 
4. Scanning occurs in sections (e.g., keyboard, then the control buttons, then the word prediction buttons). 

**You might find it helpful to sketch out potential scanning patterns using a tool like [Excalidraw](www.excalidraw.com).**

For this step-by-step guide, we will be working within a [keyboard with word prediction design.](https://unc-project-open-aac.github.io/OS-DPI/#keyboard_predict_AE_pattern_examples_1-1) 

<img width="480" alt="image" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/27be3620-6468-48c7-9d7c-ed0e93233197">

Download and open the [file](https://unc-project-open-aac.github.io/OS-DPI/#keyboard_predict_AE_pattern_examples_1-1) to follow along. 
The spreadsheet for this design is viewable by clicking **File**, --> **Save Sheet** in the OS-DPI toolbar.
You will see that the sheet is organized into two sheets (1) keyboard; (2) predictions. The keyboard sheet is where the content for the keyboard is arranged. On the predictions sheet, we've listed possible word predictions that will populate in the design. 
> For more information on how data is managed within sheets, check out this [resource](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Using-Spreadshets).

### **Let’s get oriented with the design.**

There are several layout components for this keyboard with word prediction design: 
1.	Display (or Message Window)
2.	Word prediction grid (i.e., ‘grid predict’)
3.	Keyboard grid with letters and controls (i.e., ‘grid kb’)
4.	Button (i.e., ‘Button spacebar)

 
<img width="722" alt="Screenshot 2023-10-03 at 3 32 47 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/eccbef69-35f1-4b9b-8f58-5a98d9cb893a">


This simple keyboard UI supports use of word prediction, toggling between upper and lower 
case, adding spaces, and clearing the display. The example is used to emulate multiple scanning 
patterns, including: 

1.	Scanning Pattern #1 – Every Button Linearly 
2.	Scanning Pattern #2 –  Keyboard Then Word Prediction
3.	Scanning Pattern #3 – Keyboard Row by Row
4.	Scanning Pattern #4 – Grouped Components

### **Scanning Pattern #1 - Linear**
 
Scanning Pattern #1 enables 2-switch scanning and scans each location on the screen one by one. As illustrated in the screenshot below (icon "a" is scanned first and has a yellow cue), the scanning pattern starts in the first location in the word prediction grid and then moves linearly through all parts of the layout in this example UI. 
 
<img width="722" alt="Screenshot 2023-10-10 at 2 34 48 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/8cc428bc-a8c9-4570-9a15-ed2d47ddd94b">


To achieve Scanning Pattern #1:

1.	Click on the **Patterns** tab.
2.	You can edit any of the pre-loaded patterns, but for this tutorial we will edit “None”.
3.	Click on **None**.
4.	In the Name box, type _Linear_.
5.	Check **Default** box. 
> Note: This Default pattern will be referenced in the [Methods](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Methods) tab. 
6.	Specify a preferred [**Cue**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Cues) (e.g., yellow overlay). 
> Note: The Default Cue is specified in the Cues tab. Cue options can be expanded using [**Cascading Style Sheets**](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Customize) (CSS). For a more detailed explanation on the **Cues** and **Methods** settings refer to the Wiki pages [Cues](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Cues) and [Methods](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Methods).
7.	Click on the **Methods** tab. In a new design, there are default Methods for your use. However, these are totally customizable. The default Methods can be deleted and replaced, or adapted to fit your design. For this simple patterns tutorial, we are adapting a default Method. 
8.	Click on **Switch**.
9.	Check **Default** box to be sure that this pattern is activated. You may have other scanning patterns loaded into the design, but the one specified as **Default** will be activated. 
10.	For this example, we are enabling 2-switch (i.e., 2-key) scanning.  The **Key Handler(s)** define the signals, keys, conditions and responses used. The **Key signal** dropdown defines if activation is on the key being released (e.g., **Key Up**) or when depressed (e.g., **Key Down**). The **Keys** dropdown defines the key associated with the specified Responses (e.g., next, activate) and any Conditions that must be met. 
	
Video tutorial of above steps: [link needed]


### **Scanning Pattern #2**

Next, let’s look at the steps to create a scanning pattern that scans the keyboard (letter-by-letter) and then scans the word prediction bar. 

<img width="704" alt="Screenshot 2023-10-10 at 2 28 51 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/1b2eade0-8ad7-4ada-9ac7-39a4d6a00ec0">

To achieve this scanning pattern:

1.	Click on the **Patterns** tab.
2.	You can edit any of the pre-loaded patterns. For this tutorial we will edit **None**. Click on **None**. 
4.	In the **Name** box, type _Keyboard then Prediction_.
5.	Check **Default** box to be sure that this pattern is activated. You may have other scanning patterns loaded into the design, but the one specified as **Default** will be activated. 
6.	Specify a preferred **Cue** (e.g., yellow overlay). 

_**This scanning pattern differs from Scanning Pattern #1 because in this pattern, we need to specify the components of the screen to be scanned by adding Selectors to the pattern.**_

The example UI includes a keyboard grid with letters and controls, a word prediction grid, and a 
space button. We will define a **Pattern** using **Selectors** to first scan the keyboard grid, then space 
bar, then word prediction grid. For this design we need 3 different **Selectors**. 

Follow these steps to add **Selectors** to the **Pattern**:

1.	Click on **Add** in the toolbar, then **Selector**. Repeat so that you have a total of 3 **Selectors**. 
2.	We are only using the **Filter** in this design, not the Group By or Order By pieces. Those can be deleted by clicking on each, then **Edit**, **Delete**. Or, you can choose to leave them empty. 
3.	Add a **Filter** by clicking on **Add**, then **Filter**.
4.	In the **Filter** box, type _#ComponentName = 'kb'_. “#ComponentName” is a built-in **Filter** in the OS-DPI which specifies the Name property of the component. Here, _kb_ stands for keyboard as it was named _kb_ in Layout. (see screenshot below)

<img width="804" alt="Screenshot 2023-10-13 at 2 26 35 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/32139dc7-df5e-4f85-86e7-e277f0e5c1e1">

5.	In the second **Selector** box, add another **Filter**.
6.	In the **Filter** box, type _#ComponentName = 'spacebar'_. In this example layout, the spacebar was defined as a separate **Button** component, separate from the keyboard and word prediction grids.
7.	In the third **Selector** box, add another **Filter**.
8.	In the **Filter** box, type _#ComponentName = 'predict'_.

Video tutorial of above steps: [link needed]

### **Scanning Pattern #3**
Next, we will look at how to create a scanning pattern that scans the keyboard grid (row-by-row instead of letter-by-letter as we did previously), then the spacebar button, then the word prediction grid. 

<img width="806" alt="Screenshot 2023-10-13 at 2 55 57 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/25030606-f992-4829-8df8-c0a6571f58fc">


To achieve this scanning pattern:

1.	Click on **Patterns** tab.
2.	You can edit any of the pre-loaded patterns, but for this tutorial we will edit **Row Column**. Click on **Row Column**.
4.	In the **Name** box, type _Keyboard with Rows then Prediction_.
5.	Check **Default** box.
6.	Specify the **Cue** according to your own design.

_Just like Scanning Pattern #2 described previously, this pattern requires the use of **Selectors** to determine areas of the screen to be scanned. For this design we again need 3 different **Selectors**._

1.	Click on **Add**, then **Selector**. Repeat for a total of 3 **Selectors**. 
2.	Add a **Filter** by clicking on **Add**, then **Filter**.
3.	In the **Filter** box, type _#ComponentName = 'kb'_. 
4.	**Group By** – from the dropdown box select #row.
5.	Specify the **Cue** according to your own design. You may decide to make the **Cues** differ so that components are highlighted in different colors. For example, make the **Cue** for the keyboard yellow and the other cues red. 
6.	In the next **Filter** box, type _#ComponentName = 'spacebar'_. 
7.	In the third **Selector** box, add another **Filter**.
8.	In the **Filter** box, type _#ComponentName = 'predict'_.
NOTE: The order of the Filters determines the order of scanning components. 

### **Scanning Pattern #4**

Lastly, we will look at how to create a scanning pattern that scans groups of components within the design. The defined groups include (1) word prediction, (2) keyboard and (3) space. 
 
For this design, we want the keyboard to be scanned as a group, then the spacebar, and lastly the word prediction row as a group. 

<img width="823" alt="Screenshot 2023-10-13 at 3 12 08 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/2ecc08c1-79a0-4eaa-9a49-218eb6722321">


To achieve this scanning pattern:

1.	Click on **Patterns** tab.
2.	You can edit any of the pre-loaded patterns, but for this tutorial we will edit **Row **
**Column**.
3.	Click on **Row Column**.
4.	In the **Name** box, type _Components_.
5.	Check **Default** box.
6.	Specify the **Cue** according to your own design.
7.	You will need a **Selector** box and a **Group By** box. First, add a **Selector** box by clicking **Add**, then **Selector**. Next, add a **Group by** in the same manner.
8.	For **Group By**, select **#ComponentName** from the dropdown menu. 
9.	Specify the **Cue** according to your own design.
