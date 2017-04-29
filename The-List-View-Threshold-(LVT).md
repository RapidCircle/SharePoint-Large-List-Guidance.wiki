An LVT is the most common type of threshold, and it prevents List and Document Library views from displaying items matching its definition. In other words, the view is empty except for the following universally disliked error message:

**"This view cannot be displayed because it exceeds the list view threshold (5000 items) enforced by the administrator."* 

### What causes an LVT? 
A LVT occurs when SharePoint has to perform a query that needs to:
* Evaluate more than 5,000 items to determine if they match OR
* Returns a total of more than 5,000 items. 

### Things to know:
1. An LVT error will only impact Lists and Document Libraries that contain more than 5,000 items. 
2. Items that have been deleted, and remain in the Recycle Bin, are still evaluated as part of any view, and are therefore counted against the 5,000 items. To put it another way, for the purposes of the LVT, they are not deleted.
3. Unless the Views is configured to "Show all items without folders", the 5,000 limit is applied per folder. So, if you never have more than 5,000 items in sa single folder, and the view is configured to "Show items within folders", then you will not hit an LVT.
4. Clicking on the heading in a List View the same as performing a query, and will therefore trigger LVT restrictions. 

### Examples
To make this clearer, lets work through some examples, via a ficticious Document Library called "Project Documents", configured as follows:
* Contains 18,000 documents, spread equally across the root folder and 3 customer subfolders
* The documents are owned by 6 people, including yourself.
* There is a priority field (1-10), Classification (3), Language (7) and Business (5)

Now lets look at Views that might be created in this document library, and then determine if they will be subject to an LVT or not:

* View 1: Sort by Modified Date, descending, item limit restricted to 100. 
  * Subject to LVT: All items have to be evaluated to determine the order they should be shown.
   
* View 2: View documents for a specific customer, grouped by Priority.
  * May be Subject to LVT: Where a folder contains < 5,000 items, you will not hit a LVT, and be able to group by Priority. Where a folder has >5,000 you will be subject to the LVT.

* View 3: Show only documents where I’m an Author or Editor. 
  * Subject to LVT: All items have to be evaluated to check Author or Editor, more than 5,000 in result set.
   
* Advanced View 4: Advanced View 4: Where Language is Dutch, and Classification is Most Confidential. 
  * Subject to LVT: All items have to be evaluated to check author, more than 5,000 in result set. 

For details on how to work around these LVT's, see [Examples](Examples)

### LVT Error Messages
There are a number of error messages associated with an LVT violation, collected below are some of the more common ones:

1. This notification is a warning that the current view doesn't contain all items meeting the view criteria. You'll see this when:
    * Accessing a List or Library view that has resulted in a query that needs to evaluate more than 5,000 items or documents, AND 
    * Is on a site with the “Metadata Navigation and Filtering” feature enabled, AND 
    * You have specified a “Navigation Hierarchy” or “Key Filter” via the “Metadata Navigation Settings” at the List level.
![Error Notification 1](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/error_notification_1.png)

2. This notification appears when trying to sort or filter a List or Document Library view by clicking on the column label in the view header. It indicates that this operation would result in a query that needs to evaluate more than 5,000 items or documents. 
![Error Notification 2](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/error_notification_2.png)

3. This notification appears in the “List Settings” page, and displays the number of items in the current List or Library. It indicates that your list is now subject to the List View Threshold restrictions, and that those may impact views and other List or Library operations. 
![Error Notification 3](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/error_notification_3.png)

### Finally
Having more than 5,000 items in a List or Library **doesn’t** mean you **will** run into a LVT, that will depend entired on the configuration of the Views you require, and the operations you perform. <TODO ADD LINKS TO GUIDANCE>

**It wasn't really your Administrator, it was someone far, far, away in the depths of the Redmond campus.*