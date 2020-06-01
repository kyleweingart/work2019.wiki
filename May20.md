**May 1, 2020** 8.5 hrs

1. Created ClipWindow View and ClipController Controller for the new Clip tool.  Initially has some trouble getting the view and controller paired together but I think this was because i was not defining the controller correctly in the view. 
2. Added logic to add combobox/store/etc. to the window through the controller. Currently in process of grabbing layer names from the map and adding them dynamically to the clip layer dropdown list. Next I need to run the clip on that layer (hard coded) as a proof of concept - then continue with adding more logic to the clip layer window, etc. 

**May 5, 2020** 9 hrs

1. worked on new Clip tool - added new combobox and hard coded values - spent a while getting everything to work - but eventually got things clipping by Virginia boundary. 
2. took a look at Michaels work with the WGS10 - and looked at Andrea's suggestions - need to follow up in the morining. 

**May 6, 2020** 9.5 hrs

1. responded to Andrea regarding the viability of using geoTiffs vs Grib2 for the imageMosaics - he recommends geoTiff due to 'COGS' and overall speed.  This is all documented in the Sea Island portal and copied here: 

        1. Faster to read (even if you compress it, suggest using DEFLATE compression)

        2. Can have overviews (the COG standard suggests using overviews for anything that's larger or taller than 512 pixels, can be done using gdaladdo)

        3. Paves the way for moving the storage from disk to S3 later down the way, thus reducing costs. If this is the long term direction, it would be beneficial to start creating the GeoTiffs as valid COGs right away, then all you have to do when the time comes, it's to move the files.

Given the above, moving to GeoTiff would be beneficial for the processes performance wise, which is one of your pain points no?

For COG generation, see https://trac.osgeo.org/gdal/wiki/CloudOptimizedGeoTIFF#HowtogenerateitwithGDAL but also https://gdal.org/drivers/raster/cog.html (only for newer versions of GDAL).

2. Slacked with Michael about TOA/TOD data- we discussed the following: 

    1. creating 4 layers for each TOA/TOD layer is optimal.
    2. i like TOA227, TOA228, TOD229, TOD230 as naming convention
    3. current postgres index tables - we need to purge some of these, etc. 
    4. STORMID, ADV, and SPD custom dimensions - and TIME too since we already have it
    5. index the fields on postgres tables for better performance - should also do this with our existing tables for better perormance

3. worked on the CLIP tool - there is now 2 comboboxes with dynamically created stores - I can now clip multiple layers with different state boundaries and get good results the majority of the time.  There are still some issues with assertion layer errors and layers being in the stores multiple times. 

**May 7, 2020** 8 hrs

1. worked on updating the new NF1 meow geoTiffs.  had an issue with the zip files which slowed me down - eventually unzipped locally and pushed to S3 and EFS.  
2. have to restart tomcat when switching out/updating the API in core.properties - might need to do this on dev and prd for basin combobox store to update

**May 8, 2020** 8 hrs

1. Continued on getting the NF1 basins in the slosh explorer. updated webclient and server with new code and created pull requests. 
2. updated locations table and basins_clipped and other necessary configs to get everything working correctly in dev
3. fixed bug with Surge Flags Karen noticed when doing QC - redundant fire event found which had accidentally been uncommented 
4. staged everything so that update in prd will be quick and easy (hopefully)
5. debugged PAR issue with update button on Surge Explorer

**May 11, 2020** 8 hrs

1. finished all NF1 slosh data related updates. 
2. fixed bug with par button not enabling the update button on click 
3. started working on CQL filter for WMS get info request - having issues creating the request -  not getting any data back. 

**May 12, 2020** 8 hrs


1. spent a few hours in the morning looking over Bacon's TOA data that is published in dev geoserver.  created a new branch to use that data for the wind timing flags.  Gave Michael a few of my observations.  He is going to blow away the layers and data stores we have now and do a new round of layers with just Dorian and Florence- Fix the TOD name, get the NoData value right, no time dimension, and do the new projection 3857. 
2. answered GeoSolutions questions regarding return format of WPS
3. started working on clip layer tool again - added functions and spendt time trying to clear value in combobox

**May 13, 2020** 8 hrs

1. pushed my new clipbutton iweb modules changes to my dev environment following process outlined by Patrick in slack. 
2. worked on clip button - updated when store is loaded - it is now loaded when the trigger button is clicked(downward button on combobox). This makes it harder to add the same layer multiple times- I also created logic to clear the default value from the box after it is selected and when the window is closed. These changes should make it much more difficult to run into the issues with multiple versions of the same layer being created. 

**May 14, 2020** 8 hrs

1. spent the morning taking care of all the issues that were assigned to me yesterday.  I changed the excessive rainfall colors, created a tooltip for the par button, and put the new slosh data in the library. 
2. worked on clip layer tool - started adding a checkbox to use base layer location - but this might prove difficult as most of the code for that is in webclient.  Is it possible to move some logic to the webclient to get base location information?  I'm currently not 100% sure about this- need to discuss with another developer and/or explore webclient to see if anything similar has been attempted or done. 

**May 15, 2020** 8 hrs

1. worked on the timing report at single location
2. refactored the code to use WMS GetInfo Requests with the new data format instead of the WPS
3. main concerns at this point are the Wind Probs - we need that data in the new format for me to test with. It might be possible to just return the highest time value possibly?

**May 18, 2020** 10 hrs 

1. meeting with GeoSolutions to go over WSP work, vanilla GeoServer build, etc. 
2. reworked timing flags to use CQL_FILTER instead of Dimensions - redid attribute indexes, etc. 
3. refactored Timing Report to work with the new data - added error handling, etc. 

**May 19, 2020** 8 hrs 

1. started exploring WMS Get Info requests with the wind speed probability data using cql filter to get time granules out at 120 hours, also figured out you could use the time dimension (if it is available) to get the largest value returned.  There are serveral out of the box options that do not require using the custom WPS processes. 
2. pushed new build to my dev env with changes from timing flags and toa single locaiton report - the merge left a few relics which caused my build to fail - i had to manually click on each change and stage within visual studio code

**May 20, 2020** 8 hrs 

1. answered a few questions regarding TOA and WSP image mosaic dimension, etc. 
2. reordered toolbar and map tool buttons
3. updated some of the logic in the text viewer - disabling buttons depending on storm, handling intermediate advisories, etc. 

**May 21, 2020** 8 hrs 

1. cleaned up desk, etc and wrote new status to do list on outstanding projects/tasks and where they stand. 
2. chatted with Michael about WSP cum and incremental values and best way to create image mosaic dimensions
3. finished text viewer and then worked on new task to update the forecast advisory template for a new dataset

**May 22, 2020** 6 hrs 

1. Started/finished two issues that were assigned to me. First i finished the text viewer template issue.  I used a prexisting function to get the hour forecast and used that to control the logic. Then I worked on the intermediate advisories for the storm stats report. I just needed to add an if statement to handle intermediate advisories and update an existing function to handle the new hour offset. 

**May 26, 2020** 7 hrs 


1. Answered some questions for Andrea @geosolutions regarding some test TOA/TOD requests and null data values, etc. 
2. Worked on two additional issues that were assigned to me - reorder of buttons and storm stats reports. 

**May 27, 2020** 9 hrs 

1. Answered more questions from Andrea regarding current status of the work and reviewed some of what has been done so far regarding the new WPS requests
2. Looked at Michaels new cumulative WSP layers in geoserver.
3. Redid the wind timing report to use Michaels new data for the WSP. 

**May 28, 2020** 8.5 hrs

1. Built the new .jar files for the updated WPS processes and pushed them all to all our geoserver dev machines and rebooted tomcat.
2. Started experimenting with the new WPS processes. Seems like there are going to be some issues. Returns are highly erratic and data seems to be missing sometimes.  

**May 29, 2020** 8 hrs

1. meeting with Sea Island team to discuss work schedules, etc. 
2. worked with Michael to import new TOA/TOD layers with new no data values - we ran into issues when trying to do this with the new WPS process jar. Once we backed out everything worked well again. 