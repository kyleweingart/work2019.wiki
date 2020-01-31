**January 2, 2020**

1. Debugged TOA/TOD reports - issue when returning only 1 speed - data was getting overwritten 
2. Started looking into disabling buttons for different active tabs/reports

**January 3, 2020**

1. Disabled/Enabled the Create TOA Report buttons for when the MostLikely/Earliest Reasonable layers are not showing/not showing. The initial disable is done with the Context Menu Controller and all other enables/disables are handled within the addLayer/removeLayer functions in the MostLikely/Earliest Resonable Tool WindTimingController
2. Added a pin to the map for the TOA Report - did this by adding an event listener and using the pin.js module - still some work to do here 

**January 7, 2020**

1. Added event listeners and additional functionality to add the pin location to the TOA Report. Most of the code logic is located in the pin module, reports controller, context menu controller, and toa controller.  Listener for when active tab gets changed - this change fires event which draws/deletes pin depending on what the active tab is.  
2. got rid of some template literal for the xml request that were creating build failures

**January 8, 2020**
1. started working on timing flags.  created a new menu items in context controller and new windtiming.js file to handle the events fired in the contexxt menu.  currently i have the flags returning with an object. need to get the object into text format and add a popup window, or some other graphic to display the data. had to add the timing flag to the main.js for the event listeners to work.  also changed the ajax request to async - should probably use a callback instead.

**January 9, 2020**
1. continued working on the timing flags. updated the logic to return only 34kt timing of the displayed layer.  it now returns data in text format and i can display it with no problem.  working on the update event - currently i'm having an issue with asynch js that im working through to get the flags to change text when advisory and or layer changes. need towork on style of text and flag- use the date js object to return shortened date string, and qc the data. 

**January 10, 2020**
1. created callback to get the update event to work properly.  did some bug fixing - fixed issue where btn component could not be found when trying to enable/disable because it had not been loaded yet. finished all the logic for the timing flags. 
2. started working on formatting the date for display within the flag. 
3. looked at some data for dorian - def some issues with the data. 

**January 13, 2020**
1. added new style function functionality to the timing flags so that the color changes depending on the toa layer type 
2. looked into why the data being returned by the WPS request does not seem correct.  added new layers to my local geoserver and then used .shp provided by Karen and panoply to compare data values in different cells. it seems the shift to -180 to 180 defintely changed some cell values by averaging neighboring cells - also it seems there is a difference in the long/lat.  it seems i need to correct long by 1 degree and lat by half a degree in order for the WPS request to return the correct data. 

**January 14, 2020**
1. Found a few reasons why the data being returned by WPS request is not correct and corrected (what i could)
    - the WPS request does not return the correct data for the coordinates passed in (you need to subtract .75 from the long and add .75 to the lat)
    - while transforming the data from 0 to 360 to -180 to 180 many of the pixels got merged with their neighbor and changed to an average value - for example a pixel that may have been 3 o clock when merged might be 2 o clock. (need to updated the wgrib2 python script to reflect changes so the original data does not get changed)
    - i made an error - things were getting tagged as AM when they were PM

**January 15, 2020**
1. Did a demo for Karen regarding all the work i've been doing on the timing flags and the data QC. 
2. Decided to refactor the timing flags to use WMS instead of WPS - spent most of day redoing all this code and updating the text labels and fixing bugs. 

**January 16, 2020**
1. optimized(or tried to optimize) wind timing flags - updated logic so intermediate advisories no longer get updated - just keeps last advisory when its the same number 
2. coordinated michael to get new data in geoserver.

**January 17, 2020**
1. started working on the TOA report new layout - updated the look of the rows and the timing format, etc. 

**January 21, 2020**
1. finished the work on the toa reports - layout now is completed and just need to create some unit tests,etc. 
2. fixed the issue with the timing flags and updated the WMS request to return json - which seemed to make the overall speed much better. 

**January 22, 2020**
1. finished work on timing flags and toareports - worked on unit tests, and created pull requests for both
2. did some clean up of my remote branches - created a new git commands HOWTO 

**January 23, 2020**

1. merged the two pull requests for timing flags and toa reports into 1. 
2. removed PSurge button
3. additional updates to text, title, color scheme, button names, etc. for the timing reports and flags.

**January 24, 2020**

1. updated prd geoserver to version 2.15
2. continued final updates for timing report, etc. 

**January 27, 2020**

1. fixed bugs with psurge controller, issue with reports (right click) not working when the surge viewer was the active view (needed to update the active view to the reports tab in the reports on toggle event), enabling get timing report button at all times
2. checking geoserver, etc for toa data, etc. 

**January 28, 2020**

1. uploaded and published new high res 10m slosh meow data for NE to dev geoserver for testing. had to update the api hash map with new abbr and create a new emptyish table in postgis dev for all the config info. i will create new instance of this branch and share with karen and william tomorrow so they can test, etc. 
2. troubleshooting issue with prd surge viewer not displaying any data - all data was coming back as 0.  this was because the byte buffer array pixel value in dev was byte[390] and in prd it was byte[384]. After some investigating and finding some differences between the symbology as well on the dev and prd I finally figured out the cause of the issue.  In prd no data values were 0 when they should have been 255. As soon as I changed them to 255 the symbology between dev and prd matched up and byte[390] started to return data as expected.  I did also notice that the WCS and WMS display is slightly off - need to investigate how to manage this coordinate transormation issue. 

**January 29, 2020**

1. published new branch and shared url with William and Karen with new 10m data - also grabbed the rest of the data from William and he also provided updated shapefiles (i should document exactly what i do with each of these .shpfiles)
2. checked out gesolutions and there different geoserver support packages
3. revisited the process to download new flood inundatin layers and publish flood inundation layers to geoserver - seems like there still might be some discrepancies in dev and prd - also might be other discrepancies with how the tpcprob wind data is getting published too. 

**January 30, 2020**

1. loaded all the new NE1 slosh data and published in geoserver.  updated my how to notes with additional info on the associated shapefiles, etc.
2. did a review of all the tools in the HVX application that are curently making synch calls - need to refactor all of these as best practice. 
3. did some investigating on why the EXT.AJAX.Request was sometimes returning no data for the timing flags - i changed the WMS request to 1.3.0 and deleted the defaultXHRHeader param from the request - this seemed to help - a pretty intensive 10 minute test produced no no data results.  Very strange as the url created by the WMSGETINFO OL created a result but then ext.ajax complained about missing a value. 
4. started refactoring the timing flags so they will be asynch - this was an easy fix for the initial right click create event but its a bit more complicated for the update event.  

**January 31, 2020**

1. refactored time flags so they will be asynch and also removed the flag layer when updates occur so that they will dissapear and then come back in similar fashion to the wind timing graphic layer. 
2. Spent some time using a vanilla js ajax calls - investigating why i was getting errors sometimes when making requests to get the time data.  Eventually i think the culprit was having the time data variable set globally. 