With Excel 2016 and Access 2016 you can work with up to 50,000 items without List View Threshold issues, as they automatically process list/document library data in small batches. This is a technique that stays below the List View Threshold, and doesn’t adversely impact the service performance of other users.

You should setup your view according to the “Quickstart” instructions. [Link](Quickest-Way-To-Get-Access-To-Your-Documents). 

## Excel
You can export a list/document library to an Excel Table, creating a one-way data connection between the Excel table and the list. When you update your data from the list and refresh the Excel table, Excel 2013 replaces the Excel data with the latest list data, overwriting any changes that you made to that Excel table. 

Once the data is in the Excel table, you can take advantage of the many data analysis features of Excel 2013, such as PivotTable reports, professional-looking charts and spark lines, conditional formatting with icons, data bars, and color scales, and what-if analysis operations. For more information, see Synchronize a list with a spreadsheet program.

[Synchronize a list with a spreadsheet program](https://support.office.com/en-ie/article/Synchronize-a-list-with-a-spreadsheet-program-bfb2ea48-6118-4fa9-abb6-cced9424e5d9).

### Exporting batches of 50,000 items to Excel
To export more than 50,000 items, create additional views that filter content based on ID.
* As previously mentioned, the ID column is a special column in SharePoint. 
* You can filter based on ID, even if the resultset will contain more than 5,000 items.
* This enables you to Page your results in batches of 50,000 for export to Excel as follows:
![Export in Batches](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/Excel_Batches.png)

### Things to know:
* When exporting to Excel, in addition to the columns displayed in the View, all "Required" columns are also exported. This includes any columns in the list, visible or hidden. This can result in a LVLT when a list contains more than 12, required columns of type "Lookup". This issue has been reported to Microsoft, and there is currently no workaround. 

## Access
More details on Access to come, with most of the capabilities limitations being identical to Excel. The major advantage of Access is that list/library contents is synchronised. So you can modify and maintain items via Access, and have those changes updated back into SharePoint. 
