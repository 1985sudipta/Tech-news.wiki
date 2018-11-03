Today we store all our data on the computer to find it faster when the necessity arrives. As a result, we get a lot of files and a ton of data within them. Thus the file handling becomes a nightmare. As we find some data are relative to some other data, so whenever we change one of them, we need to change the other part to maintain the correct data flow.
 
To overcome this situation, some Database Management Systems (DBMS) like Oracle, MS SQL Server, My SQL, and MS Access are used. However, to manipulate data on these systems, you need to hold a good command over Sequential Query Language or SQL. Therefore those applications become unworthy to the unskilled hands. 
However, if our work is not too complicated then we can use MS Excel instead of DBMS. 

MS Excel has remained an inevitable part of our daily life from our school days. Therefore we are quite familiar with its simple user interface. However, MS Excel is a very powerful tool it can be used to [create custom functions](https://www.techintak.com/custom-function-in-excel-learn-these-simple-tricks/) and has the ability to maintain data integrity. We can use the later one for relating various data of various Excel files with automatic update feature, which means if we change a value in “AA” field of file “A.xlsx” and if “AA” field of file “A.xlsx” is linked with “BB” field of file “B.xlsx” then, the changes will reflect on “BB” field of file “B.xlsx” automatically. But, how can we link the data of those files? Today, I will walk you through the way you can link data between various files and sheets in MS Excel.

**## How to establish the link between various worksheets and files**

Establishing the link between two data fields of two different worksheets or file is the first step in Excel data integration. First of all just ensure source and destination cells are containing the same formatting to get the proper reflection of data. For example, if your source file is in “Currency” format and destination cell is in “General” format, Excel will display an error rather than the correct data. There are 3 methods of creating links between Worksheets and Files. I have illustrated these methods here, just take a look.

**### 1st Method**

When we are about to create the data connection we need to open those files first. Now, copy the source cell which you want to be shared. Then switch to the destination file and right-click on the destination cell and select “paste special”. A bunch of option will appear in front of your screen, select “Paste link” and save the document. Now whenever the source data will change, it will be reflected on the destination file as well.

**### 2nd Method**

 Open both files and then click on the destination cell. Type “=” and then switch to the source file. Now click on the source cell. Now open the destination file and hit the “Enter” key. Your data connection has done.
If you click on the destination cell, you will see on the formula bar a long list of symbols and words, do you know what are they? Let me explain what does that stands for.
The portion which is covered under square brackets is the source file name (with the “.xls” or “.xlsx” extension). The next part is the sheet name (e.g. Sheet1, Sheet2 etc), then an exclamation mark (!) and finally the cell reference number followed by a dollar sign ($a$5, $d$7, etc) of the data source. 

**### 3rd Method**

If you manually type the data source address, it is also accepted here. Click on the destination cell and type the complete address of the data source. Begin with a “=” sign, then type the file name with extension and wrap it with square bracket (‘[filename]’). Place a “!” sign and write the Sheet name (‘Sheet1’) and finally write the cell number (“a5”) and hit the “Enter” key.
Just remember, if both source and destination files are in the same directory then write only the file name but if it is not, then write the complete path of the source file. In that case, the entire path including the Sheet name should be within a single quote (‘c:\abc\[abc.xlsx]Sheet1’! $A$3). Therefore it is advisable not to use the 3rd Method in these cases.
Linking a range of cells
A range of cells can also be linked in MS Excel. Select the cells and copy them from the source file and click on one of the left cells of destination file and paste them at the destination file using one of the above-mentioned methods and then save the file.

**## How to remove Security alert**

Whenever the source value changed and you open the destination file you will see the previous value and a security alert, asking you to “enable this content”. If this message annoys you then you can change this security setting. On that page, you will find “Open the Trust Center” link, click on it. Now at the left side click on the “External Content” option, now select the “Enable Automatic Update for All Workbook Links”.  Click on “Ok” to save changes, and the message will not bother you from the next time.

**## Automatic calculation**

If you want to update the link formula automatically when the source is updated then you should activate the Automatic calculation option. Click on the top-left corner of the Excel file and click on “Excel option” button at the bottom. Then click on “Formula” at the left side panel. Now under calculation option select the “Automatic” option and save the changes.

**## Conclusion**

Hopefully, this topic will help you to combine your various Excel files into one. I have shared the methods from the best of my knowledge. 