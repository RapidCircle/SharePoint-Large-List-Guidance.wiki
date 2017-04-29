This optimisations is self-explanatory, and comes down to ensuring that there is no single folder in your Document Library that has more than 5,000 items.

This recommendation is likely to be a controversial topic in the SharePoint community, since the "Folders versus Metadata" battle has raged since the very earliest days of the product. I'm not going to wade into that discussion (right now), I'm just here to point out that for some scenarios this is a perfectly reasonable way to solve the problem. 

If you have gone down a path where you have chosen a flat structure, and metadata to manage documents, and you don't see a natural way to implement folders, then I would recommend against arbitrarily creating folders. Instead, first take a look at [Optimsation 2](Optimisation-2:-Column-Indexing) first.

## Things to Know:
* If you construct a view and use the “Show all items without folders” option, you’ll encounter the LVT, even if documents are in folders.
* Document Sets are effectively a Folder
* Folder is a Content Type that you can inherit from, to create Parent-Child relationships inside lists and libraries. 
