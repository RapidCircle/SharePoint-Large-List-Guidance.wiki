Working with Large Lists can require the creation of multiple views, based on column indexes, that ensure the total number of items returned are less than 5,000. This can be inconvenient, requiring duplicate effort to set them up, extra maintenance effort, and the UI doesn’t support it well.

“Filter” Web Parts are an alternative ([Link](https://support.office.com/en-us/article/Connect-a-Filter-Web-Part-to-a-List-View-Web-Part-4f3f6c10-0a1b-479d-8b4d-c4f1bf49bb3f?ui=en-US&rs=en-US&ad=US))   
![Filter webpart](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/add_webpart_filter.png)

## Things to know:
* These web parts essentially allow you to get a value from one place, and pass it to another as a filter value. So, a “Choice Filter” could list the classifications, and filter the List View for you, meaning you don’t have to create a view for each choice.
* There are a number of different types of filter web part that you can take advantage of.
* Note: To enable connections on SharePoint Online List View Web Parts you must enable “Server Rendering”. Web Part Settings > Miscellaneous   
![Web Part Settings](https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/Screenshots/list_webpart_miscellaneous_options.png)
