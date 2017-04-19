* The key to overcoming the LVT, is the creation of a single filter, that uses an indexed column, to return less than 5,000 items.
* Once a column is indexed, a query doesn’t have to evaluate each and every item in the List or Library to see if it’s a match, it can use a high performance shortcut.
* Not all column types can be indexed:
 * Supported Column Types: Single line of text, Choice (single value), Number, Currency, Date and Time, Person or Group (single value), Managed Metadata, Yes/No, Lookup*
 * Unsupported Column Types: Multiple lines of text, Choice (multi-valued), Calculated, Hyperlink or Picture, Custom Columns, Person or Group (multi-valued), External data
* Creating a new column index is straight forward, with the following document providing guidance: [Link](https://support.office.com/en-us/article/Manage-large-lists-and-libraries-in-Office-365-b4038448-ec0e-49b7-b853-679d3d8fb784?ui=en-US&rs=en-US&ad=US).
* Important things to know about Indexes:
 * They are only used by Filters. They are not used in Sorts, Grouping or Totals.
 * Only the first filter in a view uses an index*. This means your first filter should be the most restrictive (when using AND), meaning, it results in the least number of items (<5,000).
 * **New:** Once a list is >20,000 items (was 5,000), you can no longer create indexes due to the LVT. 
 * **New:** SharePoint Online has an Auto-Indexing feature, which will analyse your views, and automatically create appropriate indexes as your list approaches 5,000 items.
 * The ID (List) and Name (List/Library) columns are always index