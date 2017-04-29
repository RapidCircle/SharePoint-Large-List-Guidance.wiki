The Metadata Navigation feature is designed to provide features that enable you to quickly navigate through large sites. It does this by providing a way to define a navigation hierarchy, and then (optionally), by managing the indexes required to support it. 

There are three important capabilities this feature introduces:
1. The ability to use “Compound Indexes”, which means you can restrict the result set to less than 5,000 based on two filters at a time, rather than just one. 
2. Fall back queries that automatically create a limited query in the event that a view is subject to a LVT. A notification is displayed across the top warning you that not all items are displayed. 
3. Additional UI elements that make it easier to take advantage of the features listed above. 

More information about the Metadata Navigation Feature: [Link](https://support.office.com/en-us/article/Configure-metadata-navigation-for-a-list-or-library-a8ddfcd1-a486-4e0f-b1b1-f10ca79fa9bc)

##Things to know:
* It can only automatically manage indexes for you on lists with < 5,000 items. Above that and you will have to create the compound indexes manually (this looks like a bug). 
* Fall back queries will only take effect after you have enabled the feature on the list by configuring either a “Navigation Hierarchies” or a “Key Filter”. 
* You may need to activate the feature on your Site first   
![Managed Navigation And Filter Feature](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/managed_navigation_and_filtering_feature.png)