**May 1, 2019**

1. Sick Day

**May 2, 2019**

1. Surge Explorer - tested existing BASINS that we have in high resolution, prepared for demo of new surge explorer
2. Demo/meeting with Jaime Rhone and William from NHC?
3. Started working on adding new basin layer into the locations table in PostGIS and Geoserver. 

**May 3, 2019**

1. Finished adding new basin layer into the locations table in PostGIS.  Added How to Doc to folder outlining the process.  Had issues with the projection- new data was initially showing up on null island. 
2. Started QC of all the new high res geotiff basins we currently have. Changed tide logic slightly to only show high tide button option. 

**May 6, 2019**

1. Finished QC of all the new high res geotiff basins 
2. Changed tide logic for Boston/Providence, updated title of Mom and Meow explorers, got rid of config buttons, etc. 
3. Added data schemas to PostGIS for tx3 and hi8 - might need to add some dummy data

**May 7, 2019**

1. Changed text size for Providence/Boston in the Surge Explorer, deleted the export to Shapefile button, etc. 
2. Added geometry to new tx3 and hi8 data in postGIS - did this by exporting to .shp in QGIS using the export extents vector tool - then used shp2pgsql commmand line to add data and insert geom
3. pull request for all the changes 
4. changed API for basins endpoint - did not work properly need to QC

**May 8, 2019**

1. Troubleshooting error with basins API endpoint - seems I need to update exp.basins in PostGIS with the latest data in order for the data store to not fail 
2. Started working on Potential Flooding - trying to test both creating layer with GeoTiff as source or using the ImageMosaic - was able to get layers working - still having problems with Image Mosaic - getting reader can't read list of layers errors

**May 9, 2019**

1. Got to the bottom of the error with the basins API endpoint - it seems that when I created the new tables slosh.hi8meow_agl_l and slosh.tx3meow_agl the ST_EstimatedExtent was returning null because I never ran an ANALYZE on them to build statistics.   After running the ANALYZE the following query SELECT ST_EstimatedExtent('slosh', 'hi8meow_agl_l', 'geom');  now returns the estimated bounding box as expected and the endpoint basin API works. 
2. Added the Potential Flood Tool to the PSurge toolbar as a split button and worked on all logic to make everything work correctly.  Still having issues publishing the layers as and imageMosaic but I can publish the layers as GeoTiff.  Got everything working pretty well using the GraphicButton and GraphicController as a guide - need to flush it all out tomorrow and do some testing. 
3. Contacted D Vick and boundless to get some help with the imageMosaic error- spent an hour or so in morning troubleshooting with no luck

**May 10, 2019**

1. More troubleshooting with the HVX Basin API endpoint - values of null are coming in where the table exists in PostGIS but there is no hash map key value pair - need to rename tables in PostGIS so the sql query does not pick them up
2. Potential Flooding tool - added buttons, legend, finished logic to build URL 
3. Started working on script that will use Geoserver REST API to create coverage store and publish potential flood geoTiffs

**May 13, 2019**

1. Renamed old/outdated meow basin table names in HVX DEV - e.g(sv3meow_agl_l is renamed sv3meow_agl_old) - this makes the null old basin names disappear from the drop down list
2. Spent way too much time figuring out why a WMS call to potential flood data was not working - ended up just being a CORS issue that was resolved when i added the url exception to the google CORS extension
3. Fixed the wget for the flood potential data on NHC - added additional parameters, etc. 
4. Started debugging/investigating the surge flag tool and how it is currently implemented - it is still using the old .shp meow data and needs to be migrated over to the new data. 

**May 14, 2019**

1. Spent all day working on the storm surge flags - need to create a WMS GetInfo request on every storm flag and then have it return the max depth - which is then stored in a popup
2. Got the WMS GetInfo working - still quite a bit to do within existing code framework 

**May 15, 2019**

1. Finally figured out async issue i was having when trying to get max value from array of storm surge layer values.  Needed to make the EXT.REQUEST.AJAX async=false - this fixed everything and things worked just as I had initially thought they would. 
2. Got the storm surge flags working very nicely - can add many flags - update layers and have new data refelcted, etc.  - still need to create new flag symbology and look at the viewer. 
3. meeting with David Vick about potential flooding data - he thinks we can use the same stores we used for the other RASTER Meow Explorer data and create new ImageMosaics, etc. in Geoserver with custom dimensions 

**May 16, 2019**

1. Got ImageMosaic store with Alberto to work locally on my machine - needed to delete previously created table in PostGIS and update a few of the properties files then everything worked well.
2. Took a look at the GRIB 2 wind prob data again - still having issues crating a GRIB store with custom dimensions and there is not much in terms of tutorials, etc. 
3. Started looking at creating a flag symbology for the surgeflag with ol - should find where base location flag is created.

**May 17, 2019**

1. created a few new surge flag symbology options including flags and pins - currently saved in my openlayers working folder
2. created SLDs for flood inundation - spent some time trying to figure out differnces between intervals, values, etc. - it seems what we need is values but there is some decent documentation about the raster symbolizers in the SLD cookbook        

**May 20, 2019**

1. updated storm surge button set to include a new button for the tidal mask layer - added all logic to the button, etc. 
2. updated the meow explorer button display - disable buttons were changing color after click event.

**May 21, 2019**

1. updated meow explorer to only allow 1 active button for each directory type - category, speed, tide. 
2. started adding new flag symbol to the surge flag code. 
3. meeting with D Vick about potential flooding data and tool - he is currently creating script to listen for new data and pull it down from NHC website and gettin all current data pushed to AWS and published in GeoServer. 
3. pushed all code changes from 3 branches up to keycloak and created pull request to update in master. 

**May 22, 2019**

1. updated flags in surge flag - using flag.svg as an icon with open layers
2. got new basin data from NHC - they provided new data and updates to basins we already had - started working on getting them on AWS and publishing with GEOSERVER 
3. updated text/tool tips for potential flooding surge tool

**May 23, 2019**


1. pushed all new basin high rest tiff data to AWS and published in dev and prd Geoserver instances 
2. pushed new basin .shp file data to postgis in both sitevision and dev databases
3. moved flood data to dev AWS instance to help out David Vick

**May 24, 2019**


1. QC/QA of all the newly updated basins - everything looks good. 
2. discovered the DIM_ADV dimensions for the flood inundation data were not working - the regex was not grabbing the dimensions properly 
3. meeting with D. Vick to go over the storm inundation data and tools - still some work being done on his part to fix things
4. fixed a few issues - got rid of the select all tool on the meow explorer, got new SLD working for storm-surge that shows leveed areas in white, changed return value for surge flag from 99 to X. 
5. Storm Surge inundation tool is now working with the test Alberto data david was able to provide. 

**May 28, 2019**

1. Worked on issues - finished storm surge tool, made changes to conditions controller, etc. 
2. Tried to figure out why storm surge flag is not working properly in DEV
3. incorporated new base map - changed map viewer in iweb modules
4. Noticed a few things that are no longer working - need to QC USACE, counties_states, and storm inundation tool.

**May 29, 2019**

1. Flood potential tools - troubleshooting issues - I think it was the way I was making the WMS requests in OL 
2. Added USACE districts and States_Counties to dev geoserver
3. Added granules and indexexes to flood potential image mosaics where they were missing data in dev

**May 30, 2019**

1. Finished QA of Flood tools - finished adding data/granules in the dev environment where necessary - this should all be done now and match everything in prd. 

        4 areas where tidalmask imagemosaic would not publish in Geoserver:
            1. AL0916 - Hermine
            2. AL0917 - Harvey
            3. AL1416 - Matthew
            4. AL1617 - Nate

2. added attribution for new basemap
3. fixed excessive rainfall file name change issue
4. fixed opacity issue - layers added with flood tools were not changing opacity with opacity slider (right click)
        
**May 31, 2019**

1. Surge explorer - added new BBS (West Florida) surge basin image mosaic in dev and prd and updated basin postgis layers with new .shp file
2. Pushed all surge explorer changes to PRD - added bbs to API for dropdown menu, appended old to basins no longer used in prd
3. Finished opacity slider fix for flood tools and pushed to master 