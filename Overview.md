EasyExcelFramework is designed as a highbred Keyword Testing Framework.  That is it allows you to layout an automated test test in a simple easy to read (and understand) excel spread sheet or collection of spread sheets.  

So a simple test might be something as simple as:
|Action|Target| |
|:---|:---|:---|
|Launch|Chrome|--incognito||
|URL|https://google.com/|
|Get URL|NewURL|

Note this is using [Easy Excel Framework Selenium](https://github.com/BigIan1969/EasyExcelFrameworkSelenium) addon to EasyExcelFrameworkCore.\
&nbsp;

Essentially the 1st Row launches Chrome in incognito mode.\
The second row navigates to Google. \
And the 3rd Row get's the revised URL and places in the variable NewURL
