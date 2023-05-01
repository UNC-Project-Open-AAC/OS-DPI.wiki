# Using Spreadsheets

The OS-DPI is designed to pull data from any spreadsheet. There are infinite ways to arrange the data, with each designer coming up with their own ideas.

## The Basics
* Columns define the **Fields** you intend to use in your UI (e.g., symbol, label, message). 
* Data within the cells define the **Values**.
* The **Fields** (and associated **Values**) are used to set **State** variables. 
* A **State** variable is a variable that is shared among controls. OS-DPI declarative programming for **State** variables begins with $. For example, $Speak is the default **State** variable for speech output. 
* A **Field** (i.e., column of data) named “Speak” has values for each row. **Fields** begin with #. These #Speak values are used to set $Speak (i.e., the Speak State; what is spoken aloud when a button is selected). 
* Naming conventions may be unique to each design, with some common **Fields** and likely names.
* The Content tab in the OS-DPI lists the number of rows of content data and the **Fields** that are defined. You can explore the content data and approach to organization for each of the demonstration UIs. Go to File > Save Sheet. 

## Getting Started
* Begin with a new spreadsheet.
* Name columns according to the **Fields** that you want to represent in the UI (e.g., symbol, label, message, pronounce, etc.)
* Organize the content  in separate sheets to prevent unwanted interactions.
 > Although using multiple sheets is a useful way to organize your date, you do not have to use this method. Multiple sheets can be combined into one. Start with a column to distinguish the sheets, maybe call it SheetName. Then add all the columns (and data) from the first sheet with that first column set its sheet name. Repeat for all the remaining sheets taking care to merge columns with the same name. 

***

## Demonstration UIs

**Single Words**
 
Content data: 36 rows with these Fields: #sheetName, #row, #column, #label, #symbol, #pronounce

<img width="679" alt="Screenshot 2023-05-01 at 2 11 09 PM" src="https://user-images.githubusercontent.com/113473933/235503679-083e59d2-3d90-4b76-99f1-0050ef5a23da.png">

The row **Field** defines the row number, the column **Field** defines the column number. For example, the above indicates that the word and symbol for ‘make’ should be presented on the UI design in the first row/fourth column of the UI grid. The row and column **Fields** are ignored if ‘Fill Items’ is selected in the OS-DPI Layout tab, in which case the content is loaded in the order it is listed in the spreadsheet. 