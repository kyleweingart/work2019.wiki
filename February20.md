**Feb 3, 2020**

1. submitted pull request for wind timing flags - this fixed async issue and other changes that mitll Jonathan had recommended in his review. 
2. PSugeController- got rid of all refernces and or functions that had to do with the deleted psurge Button.  Also made the request for extent async and updates some of the logic to be smoother. 

**Feb 4, 2020**

1. updated HVX API to add new item Northeast in the basin layer dropdown. Also changed order of the basin list and updated locations.location with new shapefile
2. added all these NE1 updates to PRD 

**Feb 5, 2020**

1. we are now using webpack instead of grunt for local dev environment - take a look at the package.json for additional npm commands - npm test, etc. Should also be able to npm install new libraries and import them into projects easily as well. 

`cd /Users/kyleweingart/Documents/HVX/code/hvx/hvx-src-webclient/webclient`

`npm start`

2. Worked to make surge flags asynchronous. This is tricky because it was using a loop inside a loop and the ajax requests are getting mixed up among different flags, etc.  Need to use promises or functional programming to manage the error. Adel sent me some info - good learning exercise. 

**Feb 6, 2020**

1. I solved the asynch surge flag problem mentioned above 3 different ways. <br> https://stackoverflow.com/questions/750486/javascript-closure-inside-loops-simple-practical-example <br>
        a. First I created several for loops that created serveral functions that pushed different values into different arrays depending on their index (functional programming way) - this is in the weingart-surgeflag-asynch branch <br>
        b. Second I amended the first way to get rid of the created functions and then just used the forEach index and callbacks to get the same result. weingart-surgeflag-promises <br>
        c. Third I used promises to to everything. no callbacks needed and easy to read code. 
        weingart-surgeflag-promises2

**Feb 7, 2020**

1. Finalized all my surge flag async changes, cleaned up the code, added comments, etc. and created pull request
2. Figured out how to archive branches in github so they are not deleted forever if i want to go back and look at something. 
3. cleaned up my github - lots of old branches, etc. 
4. Started updating the wind timing report - added additional fields and updated the styles

**Feb 10, 2020**

1. More updates to the wind timing reports - added hours variable and zone abbr
2. got Michael to add some wind prob data to dev geoserver for testing 
3. emailed Karen - why 0 to 90 only for TOA - wind probs are still 0-60? 
4. started adding new layer to WPS request for Wind Timing Reports.
5. tried to delete email button in side panel - but i'm having issues building - tests are failing. 

**Feb 11, 2020**

1. fixed issue with build failing because of tests - needed to delete npm modules and reinstall (npm install)
2. worked on wind timing report - updated response to include the new datasets for wind probs and handle the resulting object differently, etc. 

**Feb 12, 2020**

1. updated timing report for Karen - added deterministic rows and updated the look for her meeting
2. started working on the logic to get the deterministic wind timing data - used the wind timing reports as a guide 

**Feb 13, 2020**

1. wind timing report is now getting the deterministic data and returning a data object with all values 
2. worked on getting those values in a format that will work with my existing data object strucuture for loading into store. 
3. researching ways to sort array by multiple object properties - also need to handle cases when deterministic data does not exist. 

**Feb 14, 2020**

1. WindTimingReport - sorted the array - first i'm using the object properties to add objects for dep and arr dates using splice.  In order for this to work i created a promise which makes sure that those keys are not first - otherwise the array returns with empty objects in the beginning. 
2. updated some of the deterministic rendering, etc. - still have more of this to do, bug fixes, etc on Monday. 

**Feb 17, 2020**

1. WindTimingReport - worked on getting the deterministic rendedering finalized. This was an issue because there was a bit of a domino affect - one change here would mess somehing up downstream. Issues getting the array sorted properly when different data sets were not available etc. 
2. Need to fix the width, test for additional bugs- wsp???, rendering, how to handle no data, or 'existing data'

**Feb 18, 2020**

1. Wind Timing Report - redid the width of each column, refactored the rendering to be much cleaner, handled no data for deterministic 
2. Fixed when deterministic report was returning arr data as 'existing' at 0 hours - it now returns time stamp like the rest of the data 
3. Fixed issue with WSP - it seems that some of the WFS requests return data in different formats than others. Rather than looking for key where value is undefined the code now uses the lenght of the returned objects to create a new object for the detWindTiming.
4. investigated and discovered some new problems - what to do when deterministic data and/or probalistic data is available but TOA TOD data is not? 

**Feb 19, 2020**

1. Did some research/reconn on why the WPS request is not returning the data at the requested coordinates. This makes it necessary to shift the coords in the code. I created a new test script in my open layers repo to demo the different results when doing a WMS and a WPS request on the same dataset. 
2. After getting some info from Karen started making more changes to the WindTiming report - seems that we want no data columms at all times - unless there is no data anywhere - then we can just not add the report. 
Also can get rid of the 34kt/50mph part of the headers and make the reports smaller and the spacing between the columns better.

**Feb 20, 2020**

1. created loop through data object to check if actual data was returned by promises in timing report.  if there was data it runs the process data function - if not report is not created. 
2. added logic to create rows and cell records in the wind timing report when there is no data for TOA/TOD reports. 
3. changed row size dynamically using tdCls in the renderer and updated css to handle wsp row differently than header row. 

**Feb 21, 2020**

1. finished wind timing report - made knot/mph normal font weight. 
2. pull, merge, pull request, etc. - need to refresh browser when replacing hvx.war - took me while to figure out why old war was still showing when going to localhost:8080/home/html
3. there were issues with requests because Michael was loading WSP data in dev and prd. not sure why but might be related to new instances getting built and deployed, etc. 
4. Fixed surge flags and timing flags issues with OL6 upgrade.
5. once again looked into why WPS requests are returning different data than WMS requests (why do i need to offset lat long to get correct results) - same issue exists when i don't do anything with the wgrib2 grid tools - errors also exist when grid is 0 to 360. 
Also i tried to modify grid to be 719 but i could not get it to work properly when importing into geoserver. 

**Feb 24, 2020**

1. Emailed michael about the wind timing data - seems the TOA TOD data in dev has some issues. First the advisories are not being names correctly - they should have 3 digits for the adv number. Second, the 50kt data is not there yet. He also mentioned that there were some issues with the WSP in PRD for 2018. 
2. Worked on grid data for wind timing - created WFS request, etc. 
3. QC of my wind timing report - tough bc of data issues. etc. 

**Feb 25, 2020**

1. QC of Wind Timing
2. started working on adding new wind timing grid layer to resources tab - made WMS and WFS calls in my OL project.

**Feb 26, 2020**

1. finished wind timing grid layer as a WFS with a style function - created pull request 
2. worked on surgeController async issues - started adding promises, etc. 

**Feb 27, 2020**

1. finished working on the surgeController async issues - created promises in a few different places - promises now return the layer if it exists.  if not it is rejected and handled with a console warning. 
2. fixed an issue with the legend being added/deleted when layers were not available for the watch warnings or turning off when winds were turned off but not surge and vice versa. Now the legend stays in place until both layers are toggled off. 

**Feb 28, 2020**

1. started and finished working on the tools controller async issues. I just needed to add a forEach instead of the for for everything to work ok. (could still work on the logic as there are a few things that could potentially be better - maybe no need forEachLayerAtPixel function, etc.)
2. looked into ways to make the tools controller more efficient - at the moment there are some performance issues and other bugs when multiple layers are all turned on at the same time
(if popup already exists or highlight already exists for one layer control the order which a new popup/highlight would be created and or added.)