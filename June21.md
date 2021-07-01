**June 1, 2021**

1. Weekly Meeting with SI - /efs is working much better than /gluster - good milestone to have all the data in /efs now. 
2. Work on storm summary report - getting the report to open in a new browser window instead of as a tab in the reports side panel. 

**June 2, 2021**

1. Worked on getting storm summary report to open with the correct html and map. This was difficult because the report export logic was using existing html (active Report Tab) to export the report to a new window.  I refactored the logic and got the report working (for the most part) but i still need to debug and think about ways to make it more efficient. 

**June 3, 2021**

1. Finished storm summary report - it is now sucessfully opening with images and html displaying as desired. 

**June 4, 2021**

1. Made some quick updates to storm summary report - getting rid of column headers, changing button behavior , etc. 
2. Started working on surge flags for hindcasts and operational surge. Need to clean up undefined data and test how removeing flags and updating flags works when layers are removed/updated. 

**June 7, 2021**

1. More work on surge flags. Created new surgeFlag = true parameter for all surge layers with surge flags. Updated names of the layers and updated the logic for creating and updating the flags. Working on creating subsets for the flags for each layer and debuggin some issues that have come up with all the changes. 

**June 8, 2021**
1. Finished the surge flag work. Debugged all found issues, etc.  Figured out flags for operational surge layers. 

**June 9, 2021**

1. Updated SLD for hindcasts. Made pull request for surge flag work. 
2. Fixed bug with base location display
3. Started working on bug to fix the issues I found in the clip layer tool. 


BABY SAWYER!!!!
