**August 3, 2020** 9 hours

1. Email with Matthew Green regarding the cumulative wsp data.  Is data the max or the total?  Current data is the max and that is what the Grib2 data also has, but I'm not sure that is what Karen intended it to be. 
2. Code review of Robin's tide and river gages. 
3. Watching Isaias creep up the coast toward Richmond - monitoring, etc. 

**August 4, 2020** 7 hours

1. Fix to the tutorial - updated all references to clearance time button to evacuation scenarios, updated logic, text etc. 
2. Started push of new wps.jar to DEV

**August 5, 2020** 7 hours

1. Fixed issue with the single wind prob report not getting exported correctly.  I needet to update the field store names to not start with a numeral.  For example '34kt' was updated to 'TS'.  
2. Removed infrastructure folder from Conditions tab - also got rid of all layers that are no longer referenced in the TOC

**August 6, 2020** 8 hours

1. Replaced new .jar provided from GeoSolutions to fix issue with WPS HvxMaxValueAtPoint and WMS GetInfo returning different results.  Both results are now the same as expected. 
2. Did some research/wrote a doc/emailed Karen regarding the cumulative vs incremental vs individual WSP, the differences between each, and which ones should be used in different reports. 

**August 7, 2020** 8 hours

1. Spent majority of day attempting to refactor the click listener event for the layers in the resources tab (e.g. evacuation zones,etc.).  This was more difficult than anticipated.  Adding the interaction open layers event to the code in iweb modules did not work as expected.  I got a click event to work just fine...

**August 10, 2020** 8 hours

1. Looked at new evac zones for the Houston/Galveston area.  
2. Checked out tiff that was not loading properly in geotiff exporter. 

**August 11, 2020** 9.5 hours

1. Updating Evac Zones for Galveston and Houston Tx. Had some issues with the geometry and the fact that the data was not meant to be divided into counties.  Ended up having new layer be added to the checkbox for all the affected counties.  Spent end of day working on some PostGIS geomerty issues. Seems like the dimensions from the original shapefile are not playing nicely with some of the scripts.  ST_MakeValid function was initially not working - finally worked when i forced it to be 4D.  Still some work to do on this. 

**August 12, 2020** 8 hours

1. Finished loading the new evac zones for Greater Houston area. 
2. Added new surge breakpoint layers - created SLDs with different symbology/labels for different zoom levels,etc. 

**August 13, 2020** 8 hours

1. hotfix to the Turf.js - change Turf.intersct to Turf.BooleanPointInPoly
2. Started working on new remove flag logic/buttons

**August 14, 2020** 8 hours

1. worked on new remove single flag logic(still needs some work) - issue with the context menu hidemenu event firing before the button click event thus the click event does not get fired 
2. need to get the logic to work on both versions on the context menu controller

**August 17, 2020** 8 hours

1. finished work on remove single flag logic.  Now works for both the timing flags and the surge flags from both the context menu right click and toolbar events. 
2. this work required modifying the view to add new buttons for both the remove single flag and remove all flag events.  Also required modifying the event that was fired when clicking these buttons to either delete the closest flag or all flags - used getClosestFeatureToCoordinate() on the source of the flag layer to find the closest feature and then filter it out of the array. 

**August 18, 2020** 8 hours

1. Pull request for finished Remove Single Flag logic. 
2. Updated wind worker in reports that were pulling deterministic data to clean coordinates and unkink polygons before running the Turf.intersect - bad geometries were often creating errors and causing the report to fail
3. Investigated and discovered why WPS for text products was different than WPS for reports - seems it was pulling from the wrong advisory due to time zone differences, etc that were not considered. Updated to use appropriate advisory. 

**August 19, 2020** 8 hours

1. Fixed issue with previous days WPS time zone difference fix.  Reparsed the date object in javascript to use UTC time in order to grab the appropriate WPS data for each advisory. 


**August 20, 2020** 8 hours

1. Worked on new get forecast functionality.  Did some research on the NWC Weather API and started creating a right click tool that will allow users to see the upcoming forecast.  Currently i'm getting data back after an api call...but I'm having an issue getting my fire events to work because the new files I created are not getting picked up by webpack in my dev enviroment.  
2. Did some research regarding layout in ExtJS - found some ideas involving the use of the Ext.template and a window panel that might be the best approach. 

**August 21, 2020** 8 hours

1. Worked on hack for TOA Graphic Layers - trying to get TOA graphics for the 2 Tropical Storms that are currently active and hitting the coast at the same time to show at the same time.  This required changes to the update TOA layer - basic functionality works fine but there are some bugs when changing storms, etc. 

**August 31, 2020** 8 hours

1. Updated Evac Zones for Lee County, Florida
2. Getting caught up with things I've missed, etc - sent email to Matthew Green as it looks like report wsp and text wsp are now more aligned after changing ref_time logic
3. Seems to be a small issues with flags that i can't recreate - also having issues with rabbit mq exception publishing issues making it hard to debug. 