### Let’s first understand what’s a View? 
Views describe the way Documents and List Items are displayed in a Document Library or List. This includes the columns displayed, sort order, grouping, filtering and more. By default, you have the “All Documents” or “All Items” views, but you modify these, and create your own. 

The most common issue caused by the List View Threshold is the inability to show a particular View on a List or Document Library. Instead of the Documents/List Items, you receive the following error: 

![Error notification 4](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/error_notification_4.png)

#### How do I get access to My Documents or List Items?

* First, your Documents/List Items are safe. They’re stored in the list/library, they just can’t be shown based on the current View.
* Try accessing your Document Library/List using another view. The standard (and default) “All Items” or “All Documents” will work (unless modified) even when your list/library goes beyond 5,000 items.

1.To get access to "My Documents"
* From the Ribbon, click on “Create View”  
![Create View](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/create_view.png)
* Select "Standard View"  
![Standard View](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/standard_view.png)
* Give your view a name, optionally make it the default, and select the columns you want to show. 
* Scroll to the “Sort” section, and in the first drop-down select:
 * Name (for use in forms)
 * Folders and Documents will be sorted together  
![Sort by name](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/view_sort_option_by_name.png)
* Then click “OK” to save the view, and see all your Documents/Folders

2.To get access to “My List Items”
  * From the Ribbon, click on “Create View”: 
  * Select “Standard View”   
![Standard View](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/standard_view.png)
  * Give your view a name, optionally make it the default, and select the columns you wans to show. 
  * Scroll to the “Sort” section, and in the first drop-down select:
    * ID	
    * Ascending shows the oldest at the top, descending newest.   
![Sort by ID](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/view_sort_option_by_id.png)
  * Scroll to the “Folders” section and select   
![Folder options](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/view_folder_options.png)
  * Then click “OK” to save the view, and see all your Items.