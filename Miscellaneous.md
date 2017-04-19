## Important Information

Here is some important information that you need to look for while working with large lists in sharepoint
* Items that have been deleted, and remain in the Recycle Bin, are still evaluated as part of any query, and are counted against the 5,000 items. To put it another way, for the purposes of the List View Threshold, they are not deleted.
* Clicking on the heading in a List View the same as performing a query, and will therefore face the same List View Threshold restrictions. 
* Compound Indexes cannot be used by standard SharePoint views. This feature is only used by developers and the metadata navigation feature (see later)
* If you are not using folders in your List, turn them off in “Advanced Settings” otherwise you will encounter a LVT, even when sorting by ID. 

## Links

* An approach to taking advantage of Compound Indexes in standard SharePoint views, without having to activate the Metadata Navigation feature. [Link](https://www.linkedin.com/pulse/sharepoint-caml-using-compound-index-michael-vasiloff)
* Example using common JS libraries and JSON Light. [Link](http://www.markrackley.net/2014/12/03/how-to-create-list-views-for-large-lists-in-office-365/). 
* Designing large lists and maximizing list performance (SharePoint Server 2010) – [Link](https://technet.microsoft.com/en-us/library/cc262813(v=office.14).aspx?f=255&MSPPError=-2147217396)
* Example using jQuery DataTables and SharePoint REST Web Services: [Link](http://www.sharpcove.com/create-a-custom-data-table-in-sharepoint-2013/) & [Link](http://summit7systems.com/who-needs-a-data-view-web-part-sharepoint-rest-and-datatables-net/)
* Displaying SharePoint Search Results in a Table: [Link](https://www.itunity.com/blog/displaying-sharepoint-2013-search-results-table-877)
* Guidance on the Threshold Limits and why they are important: [Link](https://blogs.technet.microsoft.com/quentin/2014/07/15/the-list-view-threshold-stop-dont-change-it/)

## Tools
SharePoint 5000 Item Limit List View Threshold Helper - [Link](https://sp5000itemlimitthresholdhelper.codeplex.com/)
