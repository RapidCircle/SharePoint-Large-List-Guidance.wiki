<a href="http://www.rapidcircle.com"><img src="https://github.com/RapidCircle/SharePoint-Large-List-Guidance/blob/master/logo.png" alt="Rapid Circle" style="width: 100px;"/></a>

## Large Lists
SharePoint places restrictions on the use of lists and libraries that contain more than 5,000 items or documents (large lists). It does this through enforced thresholds that are designed to protect the overall Office 365 (O365) service, by preventing the execution of expensive backend queries. 

These thresholds have been in place since the release of SharePoint 2010, and while it's been possible for administrators of on-prem farms to (a) adjust the thresholds, or (b) implement a daily windows where these thresholds are not applied (sometimes called a "Happy Hour"), this is not possible on O365.

This documentation, published by Rapid Circle, provides a detailed look at these thresholds, their functional impact, and provides advice and guidance for working within the contraints they place on SharePoint solutions.

*Special thanks to Robert Tucker and Tanmay Dharmaraj and the authors of the many blogs, discussions and posts that have informed the information presented here.*

Daniel McPherson (daniel.mcpherson@rapidcircle.com)