Column Indexing is the most important, and useful technique, for overcoming an LVT violation. It does this by allowing you to perform filter on document libries and lists, regardless of the total number of items they store, providing the number of items returned is less than 5,000. In other words, creating an indexed column allows SharePoint to evaluate your query in an optimised way, avoiding performance impacts on the service.

Creating a new column index is straight forward, with the following document providing guidance: [Link](https://support.office.com/en-us/article/Manage-large-lists-and-libraries-in-Office-365-b4038448-ec0e-49b7-b853-679d3d8fb784?ui=en-US&rs=en-US&ad=US)

## Things to know:
* You can create a maximium of 20 Indexed Columns in any single SharePoint List/library. 
* Not all column types can be indexed:
 * Supported Column Types: Single line of text, Choice (single value), Number, Currency, Date and Time, Person or Group (single value), Managed Metadata, Yes/No, Lookup*
 * Unsupported Column Types: Multiple lines of text, Choice (multi-valued), Calculated, Hyperlink or Picture, Custom Columns, Person or Group (multi-valued), External data
* They are only used by Filters. They are not used in Sorts, Grouping or Totals.
* Only the first filter in a view uses an index. This means your first filter should be the most restrictive (when using AND), meaning it should result in the least number of items, and certainly less than <5,000.
* Once a list is >20,000 items (previously 5,000), you can no longer create indexes on a list or library due to the LVT. 
* SharePoint Online has an Auto-Indexing feature, which will analyse views, and automatically create appropriate indexes as your list approaches 5,000 items.
* The ID (List) and Name (List/Library) columns are always indexed. 
* Any column that you define to have a unique value requires a column index, using up some of the 20 slots.
* Some SharePoint features require indexed columns, using up some of the 20 slots.
