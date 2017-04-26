The List View Lookup Threshold restricts the number of columns of type "Lookup" that can be displayed in a single view. 

*"The query cannot be completed because the number of lookup columns it contains exceeds the lookup column threshold enforced by the Administrator"*

You can only display up to 12 lookup columns in a single view. There is no workaround to this limitation when we moving to SharePoint Online, with the only option being to break the view down into multiple views. 

### What causes an LVLT? 
A LVLT will occur anytime you have a View, with a definition that uses more than 12 columns of type "Lookup". This includes any columns displayed in a view, and any columns used to filter, sort, group or total a view. 

The following field types are considered “Lookup” columns:
1. Standard lookup columns
2. Single-value managed metadata columns
3. Multiple-value managed metadata columns
4. Single-value people and group columns
5. Multiple-value people and group columns
6. Workflow Status
7. Created by, Modified by
8. Name (linked to Document), Link (Edit to edit item), Name (linked to Document with edit menu)
9. Type (Icon linked to document)

### What can I do to avoid an LVLT?
There is no workaround to this limitation on SharePoint Online, options:
* Create two views, export to Excel, merge the views using formulas.
* Create a workflow that copies the values from the lookup field to a standard text field. 

### LVT Error Messages

1. The following error message is common across the various features that result in queries used to create views in SharePoint:
    * The query cannot be completed because the number of lookup columns it contains exceeds the lookup column threshold enforced by the Administrator

### Finally
This is not a restriction on the number of lookup columns that can be added to a list (that is 96), but the number used in a single view.
