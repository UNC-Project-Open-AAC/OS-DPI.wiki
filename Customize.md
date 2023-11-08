# Customize

You might want to change the color, size, font or other aspects of your design. Customize is an opportunity to tweak the appearance of a design further, using **CSS** (Cascading Style Sheets). This is an advanced tool for those who are interested in diving into the world of CSS. **CSS** is the language used to style an HTML document or a webpage. It describes how HTML elements should be displayed. 

We will provide a few examples, but know that there are **_many_** resources out there to get you going. 

* You might start with a Google search
* Or, this [resource](https://www.w3schools.com/Css/)


Let's take a look at different ways a design can be customized.

### Change button background colors

In the design below, the goal was to mimic the colorization of a commercially available layout. 

<img width="772" alt="colored buttons" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/1d34bced-f230-4715-904c-70fe992d80b9">


To accomplish this, columns were added to the spreadsheet with the fields **#color** and **#font** to specify the background color and font size.

<img width="1392" alt="Screenshot 2023-09-11 at 3 27 15 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/d7e222a0-6858-49ea-afb6-ae647e549fb9">

***

### Customize font size and bold text

For the below UI, the Project Open team member wanted to change button colors, font sizes, and be able to bold some text. You can see in the screenshot below how the changes are written in CSS. 

<img width="783" alt="Screenshot 2023-11-07 at 4 03 32 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/c51b9bc8-47f9-4a71-a60c-2f866ca014a9">


***

### Change button shapes and borders

For the UI below, a team member used this CSS reference to change the shape of the buttons to circles, and to modify the border radius. 

<img width="492" alt="Screenshot 2023-11-07 at 4 45 01 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/d4a7eaaa-95d9-4ca0-b5cf-99a68529befa">

Below is a screenshot of how the CSS transformed the shape of the buttons. 

<img width="773" alt="Screenshot 2023-11-07 at 4 41 04 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/f005e42f-0c3d-48b3-8407-698fa029915a">


These examples show only a few ways of customizing the look of a design using the Customize component and incorporating CSS. 

**CSS is a powerful tool with endless opportunities to customize the look of a UI.**



## Properties

### Name
The name of the Customize component, for your information only.

### CSS
You can write CSS code here to customize elements. For example, you might write
```CSS
button[#label="want"] { background-color: red; }
```
To change the color of a button with the label "want". The Elements page of the Chrome Developer Tools are a great way to find the
attributes you can use to select elements.

There are many CSS tutorials out there. Here are two to get you started: [w3schools](https://www.w3schools.com/css/) and [MDN](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps).

## Backlinks
* [[Logger]]
	* Use the Logger component to create a timestamped log of OS-DPI States, Fields and low-level browser events. When logging is active a small pulsing dot will appear in the upper right of the display. You may tweak the appearance of the dot using the [[Customize]] component.
* [[Layout]]
	* [[Customize]]
* [[Page]]
	* [[Customize]]
