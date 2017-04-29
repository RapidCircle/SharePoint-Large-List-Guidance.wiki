Where you have a large number of columns in a single list, you may encounter “Row Wrapping”. This will effectively half the List View Threshold value to 2,500. Row wrapping is where SharePoint needs to store list items in not one, but two SQL Server Table Rows because of the amount of information stored. 

You will encounter row wrapping when you have more than:
* Single line of text: 64 
* Calculated: 8
* Single value look up: 16
* Multiple lines of text: 32
* Choice: 32
* Date & time: 8
* Yes/No: 16
* Number and Currency: 12

These numbers are guidelines only, and row wrapping may take affect with less. 
