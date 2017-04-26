* The Metadata Navigation features is designed to provide some additional features for quickly navigating through large sites. 
* It provides a way to define a navigation hierarchy, and it then manages the indexes required to support it for you. 
* There are two important capabilities:
 * The ability to use “Compound Indexes”, which means you can restrict the result set based on multiple filters, rather than just one. 
 * Fall back queries that automatically create a limited query in the event that a view is subject to a LVT. A notification is displayed across the top warning you that not all items are displayed. 
* More information about the Metadata Navigation Feature: [Link](https://support.office.com/en-us/article/Configure-metadata-navigation-for-a-list-or-library-a8ddfcd1-a486-4e0f-b1b1-f10ca79fa9bc)
* Important things to know about the Metadata Navigation Feature:
* It can only automatically manage indexes for you on lists with < 5,000 items. Above that and you will have to create the compound indexes yourself. 
* Fall back queries will only take effect after you have enabled the feature on the list by configuring either a “Navigation Hierarchies” or a “Key Filter”. 
* You may need to activate the feature on your Site first   
![Managed Navigation And Filter Feature](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/managed_navigation_and_filtering_feature.png)