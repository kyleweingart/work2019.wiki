**October 1, 2019**

1. made changes to GeoTiff Export Tool and pushed them to master-Dev - new yesno flow logic, naming conventions, etc are now in place. 
2. finished work on operational slosh basin layer - refactored and cleaned up code in places, etc. updated SLD, etc. 
3. started working on new bar chart surgeviewer - goal is to also have min bar chart values 

**October 2, 2019**

1. mostly finished refactoring the bar chart surgeviewer - had to update the logic and bar and text attributes for cases when the max and min match.  also worked with adding bar charts side by side, different colors, etc. 

**October 3, 2019**

1. changed colors of bar chart - Karen had suggested different shades of blue
2. rewatched Greg video on front end HVX webclient guide
3. meeting with Timmons Group - kickoff workshop?

**October 4, 2019**

1. watched tutorials on webpack and module bundling and adding babel and did some research on requirejs, how it works in HVX frontend and within our framework. 
2. started adding clipped evac layer to geoserver/hvx 

**October 8, 2019**

1. add clipped basin layer with no overlap - created new tables in postgres, geoserver, slds, etc. 
2. push floating bar to dev

**October 9, 2019**

1. started taking a look at grib2 and wind probs again (project that i was looking into in March but never finished). Figured out how to fix paths to missing dyldlibraries using otool and install_name_tool - saved stack overflow to software docs
2. got wgrib2 to work and went through some old grib data to refamiliarize myself with it
3. meeting with Torben about using Grib2 data with Geoserver directly instead of using postgres. 

**October 10, 2019**

1. took a deep dive into wind probs and and grib2 files - came up with theory that MIT is converting all the data in grib2 over to postgres and creating a lot of redundant unnecessary data - this theory seems to have been proven correct by Karen
2. had to rebuild webclient and API - change tomcat permissions - probably due to the update of homebrew i did yesterday in an attempt to fix the wgrib2 tool
3. started looking at WCS for the surgeviewer - does not seem to have support in ol but could do an ajax request to potentially get the data returned?  so far ive not found much helpful documentation - i was able to create a GetCapabilities, Describe Feature, and Get Feature url request 

**October 11, 2019**

1. spent some time in the moring researching WCS, coming up with topics for discusstion with MIT, etc. 
2. started working with buttons in the SurgeViewer - trying to make them all default on, updated logic for when they are clicked. 
3. orderd some amazon geoserver, postgis books

**October 14, 2019**

1. spend time in the morning on surgeviewer - tried to get the buttons on each toolbar supress toggle off event if they were the only ones toggled on - Karen said that was not really necessary. Should think about potentially adding 0 as min depth though - small bug when multiple buttons are toggled on and one has mindepth of 0 is shows a much higher min depth. 
2. emailed Torben regarding grib2 files and my findings with WCS

**October 15, 2019**

1. pushed surgeviewer changes up to master-Dev
2. responded to some emails, etc., cleaned up desk and reorg
3. looked at Grib2 data, surge viewer, WCS 
4. got response from Torben regarding WCS and started fiddling with that
5. surgeviewer- attempting to make multiple calls to speed up iniital bar load - then have rest of data continue loading in the background
6. meeting with Torben about grib2 geoserver options, etc. 

**October 16, 2019**

1. meetings with MIT all day 

**October 17, 2019**

1. meetings with MIT in the morning
2. issues with potential flooding layers for Sixteen. fixes to python script - creating store and layer but not sld and custom dimension

**October 18, 2019**

1. fixed issue with satellite imagery only covering N America and not entire globe.
2. meeting with Torben about grib2 progress
3. work on button behavior after click for watch warnings (this required some code refactoring)

**October 21, 2019**

1. finished working on button behavior for watch warnings and created pull request
2. created pull request for issue with satellite imagery. 
3. started working on WCS coverage request.

**October 22, 2019**

1. WCS coverage request - reworked using binary request and grabbing data in byteArray - still having issues with async - graph is loading initially without any data. 
2. meeting with Greg and David about WebSocket connections, etc. 

**October 23, 2019**

1. meeting with Usha about build process
2. debugging callbacks in the storm surge viewer

**October 24, 2019**

1. got callbacks to work in surgeviewer - everything is now working as expected but need some QA tests, etc - new unit test? need to get error handler when abbr is not found, etc. 
2. meeting with Timmons about CI/CD pipeline and AWS 
3. started working on some QA for surge viewer. 

**October 25, 2019**

1. did a lot of surgeviewer QC work - seems the surgeviewer is sometimes returning data that is slightly different than the old WMS method - my guess is that this is due to the slight difference between 4326 and 4269. I tried to create a new projection with 4269 but it did not seem to allow the transform.  This is a pretty minor detail considering the resloution of the data is 100 feet but at pixel edges it can cause the return results to be neighbor pixel. 
2. pushed and created pull request for surgeviewer up to master-Dev

**October 28, 2019**
1. tested all the surge viewer changes in dev - found issues with Puerto Rico - col was returning from api as i1 instead of i2 - made database changes in dev but api still returned json with the wrong values - waiting to see if changes take place overnight
2. started install ubuntu on virtual box to run ansible script for dev environement build

**October 29, 2019**
1. continued trying to run the ansible script to build a dev env on an ubuntu virtual box - i'm running into issue with accessing/cloning git repos - i created new get keys and ran through all the troubleshooting steps outlined on the git help page with no resolution 
2. added new layers to rainfall under conditions tab 
3. looked into why the API is not returning proper cols for Puerto Rico - do i need to do something on the database side to make these changes permanent? not really sure why there are issues at the moment. maybe i should try to drop the index of something? 

**October 30, 2019**

1. added log to src-server and rebuilt with maven - after replacing api.war still issues with sj5
2. finally figured theat the HVX-Api needed to be restarted on dev in order for the sj5 database column updates to be updated - the API apparently caches a lot of this data 
3. replaced a bunch of the docs in the library with updated docs

**October 31, 2019**

1. Worked on surgeViewerApi - need a response that only returns surge basin if area clicked is within a surge basin - traced where the API call goes and updated SQL - still need to do some work but comments of next steps are in the code