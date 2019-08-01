**July 1, 2019**

1. Finished the majority of the basemap layer switcher.  Spend a lot of time practicing/relearning my rusty CSS skills -  hover, click, and general css colors and layout. 
2. Refactored all the code to dynamically add the options input buttons based on an array of objects - all this code is in iwebmodules/basemapselector.js

**July 2, 2019**

1. Worked on getting tooltip when hovering over button image.  Was able to use title attribute to get default behavior to work - but had issues trying to customize.  I tried a few things but nothing seemed to work.  Might need to put label inside a div container to make it customizable. 
2. pushed changes up to master so other folks can review changes and i can get some feedback. 

**July 3, 2019**

1. Updated evac zones for Camden and Puahuatank counties in North Carolina. 
2. Started CSS layout course in Treehouse. 

**July 9, 2019**

1. Started looking at the current implementation of the surge view finder to get an idea of how it works, etc. 
2. Got new evac zones for Harrison Co, Mississipi - took me a while to preprocess the data in QGIS - had to use some secondary tools in the toolbar because normal difference was not working 
3. Started thinking about the basemap layer swithcher and final changes that we need to implement before going live with the tool. 

**July 10, 2019**

1. Surge View finder - working on getting right click coordinates to cascade down into other functions - might need to use callback like the surge flag does and then toggle on?
2. Worked on getting new Flood Layers for a new storm into GeoServer and on AWS - automated script from David Vick to do this work is not live yet. 
3. Working on using curl to add new granule to image mosaic. 

**July 11, 2019**

1. Fixed bug with excessive rainfall
2. updated flood mosaic data with all the new advisories - wrote a how to doc for when the script fails
3. helped Michael implement the python script to listen for new flood data and pull new data, add granules, etc. 

**July 15, 2019**

1. Attempted to load Mississippi evac zone data to PostGIS - script threw errors - underlying data has geometry and topology issues that need to be resolved. 
2. Head request to check if a resource exists on the server is not working - started looking into the issue and researching fixes

**July 16, 2019**

1. Worked with Michael to fix HEAD request CORS issue on server.  404 errors were not returning header request due to CORS issues.  Michael fixed header on server to allow these requests. 
2. Updated North Carolina Craven County Evac Zone data
3. rewatched dev env build video to help D. Vick build a dev environment

**July 17, 2019**

1. Spent the entire day working with CSS and the basemap layer switcher to improve the look and feel.  Added cards, titles, shadow boxes, etc. 

**July 18, 2019**

1. Finished the css for the base map layer switcher.  Made image not looked stretched, onclick change border color, on entire card click fire function, zindex, reponsive, changed position. 

2. Worked on debugging/understanding implementation of  POI - need them to be added to layer after add - right now they only display if you click them on - need to change the default behavior to display without clicking them on - i think this can be handled with ext.js - there is a method called select which can be used to set default to checked.  Also need to add hover eventually. 

**July 19, 2019**

1. Worked on POI Controller and View - goal is to add POI features to POI layer when they are added through the create POI dialog box - to do this needed to select the checkbox after the new features were added.  For example- `store.loadData([['Lisa', 'lisa@simpsons.com', '555-111-5555']],  true);
  var count = store.getCount() - 1;
  grid.getSelectionModel().select(count,true);`

2. Added hover to the POI - just added title field set with the name field of the POI and made the layer hoverable property = true. 

**July 22, 2019**

1. Talked to Karen about basemap layer switcher - she wants to make some changes to the images, popup dialog, etc - I worked on changing color of layer attributions text when dark base map is selected to make it easier to read. 
2. Also tried to extend this logic to the latitute/longitude labels on the graticule - created and event in basemapselector.js and an event listener in main.js - still trying to figure out how to just change the fill style color inside of a style function

**July 23, 2019**

1. Figured out a way to change style with a new function in the main.js file - event listener fires style.setStyle to a newly created dark style function when basemap changes to a dark source. Unfortunately I could not refactor just the fill in the existing style function - but rather I had to create an all new style function which does repeat a lot of the first style function.  Since the style utilized the style function I'm not sure how to get the style object and change the fill directly. 
2. Worked with POI - finalized a bit of code - ready to see it in DEV - push up tomorrow. 
3. Treehouse JS courses. 

**July 24, 2019**

1. Poi pull request
2. treehouse js courses

**July 25, 2019**

1. POI - worked on code to add features to display when imported from a spreadsheet. 
2. POI - added zoom to selection button and handler function - zooms to selected POI features

**July 26, 2019**

1. POI - after pushing updates to HVX DEV my changes for import did not behave as expected - updated code to hopefully work and add features to display when imported from spreadsheed. While doing this I noticed some interesting pre existing logic that needs to be explored and refactored to get final result as I want it. 
2. Restyled the POI Import Window - you no longer can click the upload button without first selecting a file - made the design better 
3. Refined the zoom to selection handler - for a single point it was zooming in to far - updated params so minResolutin is 3. 

**July 29, 2019**

1. POI- worked on fixing a couple of issues with the POI. 

    1. on init all the users POI get checked on by default and show in the display
    2. when importing a .xls of POI the existing POI that are checked get reloaded and deselected

I created new event listeners and callback functions to handle select and deselect.  However still trying to understand why the number of features in the layer source is not the same as the store. 

**July 30, 2019**

1. HG Sick Day - spend a few hours working on POI but did not get much done due to distractions

**July 31, 2019**

1. Kyle Sick Day - took the time to do the Net Ninja course on Modern Javascript 
