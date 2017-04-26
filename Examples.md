Let's work through some examples, via a ficticious Document Library called "Project Documents", configured as follows:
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

## Approaches to correcting these views
### View 1: Sort by Modified Date, descending, item limit restricted to 100
View can be achieved by:
* Modified Date column can be indexed, and the O365 Programme has proactively indexed it on all Large Lists (> 4,500 items). 
* A filter can be created, based on that index, displaying only those items modified in the last 30 days (assuming less than 5,000 items have been modified in this period) by using the special [Today] operator: [Today]-30
* By using the Index, and the result set being < 5,000 items, the descending sort can be applied, putting the most recently modified first. 
* You can set an item limit, but that has relevance to the LVT.

#### View 2: View documents for a specific customer, grouped by Priority
View does not require any optimization for Folders < 5,000 items
* By breaking the Document Library down into folder containing around 4,300 items each, views performed within any folder will not experience a LVT. 
* The Folder is effectively performing the first round of high performance filtering, providing a result set below the 5,000 threshold. 
* This enables you to perform a grouping of the document by Priority without any restriction. 

#### View 3: Show only documents where I’m an Author or Editor.
View can be achieved by:
* Modified By and Created By can be indexed, and the O365 Programme has proactively indexed these fields on all Large Lists (> 4,500 items). 
* A filter can be created, based on that index, displaying only items created or modified by the user who is accessing the list (assuming they have edited/created < 5,000) by using the special [Me] operator: [Me]
* By using the Index, and the result set being < 5,000 items, you can then sort, or apply further filters on the documents, as required.

#### Advanced View 4: Where Language is Dutch, and Classification is Most Confidential.
View can be achieved by:
* If either filter on it’s own returns <5,000 items via an indexed column, then you could create a view as you normally would, and ensure the most restrictive filter is defined first. Because it’s less than 5,000 items, this would avoid the LVT, and allow you to apply the second filter. 
* However. If both filters result in >5,000 items, you will need to use the Metadata Navigation Features and Compound Indexes. 
* Compound indexes allow you to specify two filters, and, use indexes to perform the filter on each one. 
* The result set still needs to be below 5,000 items, but it makes getting there a lot more flexible.
