A number of Administrative functions are also impacted by thresholds. While these have been listed on various articles by Microsoft, improvements appear to be being made frequently, and the documentation is not specific. The following documentation tries to provide both up to date, and more specific details on the limitations.

## Create or Remove and Index
* Indexes can be created and removed on lists/libraries with up to 20,000 items. No changes can be made to lists or libraries contianing > 20,000.
* The SharePoint Auto-Indexing feature works on lists and libraries that contain up to 20,000 items.
* The Metadata Navigation feature can only “Manage Indexes” on lists with less than 5,000 items, though the indexes it needs can be created up to 20,000 items.

## Permission Management
Microsoft has identified permissions management as being limited on lists/libraries with more than 5,000 items. However, our testing on Office 365 has shown that this is no longer the case, and we could not identify a new limit. This includes the following operations:
* Break inheritance on the Library/List level, and set unique permissions. 
* Break inheritance on the Folder level, and set unique permissions. 
* Break inheritance on the item level, and set unique permissions.
* Re-inherit each object listed above. 

A restriction of no more than 50,000 unique permissions per list remains. [Link](https://technet.microsoft.com/en-us/library/gg128955.aspx).

## Delete a Folder or List
* Folders, Lists or Web Sites can be deleted until they contain more than 100,000 items. *Note: Document libraries contain hidden folders which makes this practically around 99,990.*
* You must delete items/documents until you have less than this number in order to delete the list/library. 

## Change a column or column type
Microsoft has identified these operations as being limited on lists/libraries with more than 5,000 items. However, our testing on Office 365 has shown that this is no longer the case, and we could not identify a new limit. This includes the following operations:
* Create a new column.
* Renaming an existing column.
* Changing the type of an existing column.
* Deleting column.

## Other operations
Microsoft has identified the following operations as being limited on lists/libraries with more than 5,000 items. We have not been able to confirm in testing:
* Enable or Disable attachments.
* Saving a list as a template with data.
* Copying a folder (renaming in testing was ok).
* Create a lookup column that enforces a relationship.
* Content and Structure does not work.
* “Quick Edit” will not work.





