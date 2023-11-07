# Customize

You might want to change the color, size, font or other aspects of your design. Customize is an opportunity to tweak the appearance of a design further, often using **CSS** (Cascading Style Sheets). This is an advanced tool for those who are interested in delving into the world of CSS. **CSS** is the language used to style an HTML document or a webpage. CSS describes how HTML elements should be displayed. 

We will provide a few examples, but know that there are **_many_** resources out there to get you going. 

* You might start with Google
* Or, this [resource](https://www.w3schools.com/Css/)



Let's take a look at different ways a design can be customized.

### Make the spreadsheet do the work

In [this](https://unc-project-open-aac.github.io/OS-DPI/#halves_v3_colors_7_3_23_23-1) design, the goal was to mimic the colorization of a commercially available layout. 

![image](https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/af1825b2-6a7d-48d9-b0ad-9f88a14adaba)

To accomplish this, columns were added to the spreadsheet with the fields **#color** and **#font** to specify the background color and font size.

<img width="1392" alt="Screenshot 2023-09-11 at 3 27 15 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/d7e222a0-6858-49ea-afb6-ae647e549fb9">





### Harness the power of CSS

The goal of a [different](https://unc-project-open-aac.github.io/OS-DPI/#kb_thirds_v1) design was to change button colors, font sizes, and boldness. 

All the customization is written in CSS, none of the work is in the sheet. 


<img width="1280" alt="Screenshot 2023-09-11 at 3 40 24 PM" src="https://github.com/UNC-Project-Open-AAC/OS-DPI/assets/113473933/eab687f0-4cf8-4982-8e91-fbe601bb85e3">

These examples show only two ways of customizing the look of a design using the Customize component to incorporate CSS.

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
