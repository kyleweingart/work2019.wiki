**Feb 1, 2019**

1. Reviewed Geoserver guide Ch 8- Performance and Caching. It might be necessary to review this chapter and make some changes in how we cache our data in AWS in the future.  There are options for metatile size - which may help labeling, disk quota, etc. 
2. Spent time trying to understand why the Tile Layer option in the Geoserver admin gui was throwing errors.  Getting error that states that layer config does not exist in goeserver for some layers.  Might need to delete the config files in geowebcache for layers that do not exist in geoserver.  This is somewhat documented in the 'How to Guides'
3. Worked on the Surge Warning tool.  Added a new button and controller to the toolbar.  Running into some CORS issues when trying to make the KML request to NHC.  We need to grab the data from NHC and put it on our own server. 

**Feb 4, 2019**

1. Installed Google Chrome Extension to bypass CORS for dev purposes. 
2. Worked more on the Surge Warning tool.  Working on a hover tool - which might be unnecessary.  when using the (extract styles: true) option - I'm still trying to figure out how to read the features and add a title value. 

**Feb 5, 2019**

1. Finished the hover tool on the surge warning controller and tweaked the buildURL function to work with how the data is named.  Not sure if we need to support the very few intermediate advisories that are available. 
2. Cleaned up some files, did some computer cleaning, etc. 

**Feb 6, 2019**

1. Sick Day

**Feb 7, 2019**

1. Code Review - went back and took a look at a few months of my JS Bootcamp materials.  Specifically node and constructors.  Contructors are very common in EXT.js so I thought a refresher would be useful.  It was also good to go back and review node and thing about the back end in a big picture way.  Node allows you to write back end code in JS without any need for a browser. 

**Feb 8, 2019**
1. Code Review - reviewed the Express server chapter regarding API and HTML routing and different server requests. 
2. Worked on the surge warning controller- changed the URL parameters after Michael updated the server and figured out how to validate a url to see if it exists.  I needed to do this because the logic we currently use to create the URL does not support intermediate advisories at all...but there are a few surge warning kml files for intermediate advisories.  

**Feb 11, 2019**
1. Completed and tested validation code I was working on Friday.  Surge controller can now handle intermediate advisories if they exist. 
2. Finished Watches Warning Tool - integrated the surge warning btn and controller with the wind watch warning btn to create a split button that uses two different controllers. Had to reorganize some logic and move some code around.  

**Feb 12, 2019**

1. Created pull request to push all WatchWarning tool changes into production. 
2. Started working on the excessive rainfall issue.  Identified shapefiles that are on data.hurrevac.com that need to be converted to KML,JSON, or GML to work with Open Layers or need to be configured/added to Geoserver to create a WMS service. I think it would be easier to convert to KML on the server using OGR2OGR tool and then grabbing the KML directly through the Open Layers client.  Issue is that these shapefiles are updated frequently and would contantly require updates and refreshed in PostGres/Geoserver.  
3. Downloaded shapefile locally and converted it to KML using OGR2OGR. Created map locally in my open layers examples. 

    `ogr2ogr -f KML /Users/kyleweingart/Desktop/kml/ExcessiveRain_Day1_latest.kml   /Users/kyleweingart/Desktop/EXCESSIVERAIN_Day1_latest/94e1215.shp`  

**Feb 13, 2019**

1. Finished excessive rainfall outlook.  Added 3 check boxes under the Conditions tab for Day 1, Day 2, Day 3.  Finished the style function based on the OUTLOOK attribute and existing styles found on NWC website.  Also added some altstyles which I thought looked better.  Pushed all the code/logic from my local computer to HVX.  Everything is up and running.  I still need to change the source URL of the data once Michael has a chance to convert .shp to KML

**Feb 14, 2019**

1. Review Day- spent the majority of the day reviewing the Geoserver Rest Interface - this led me down a few rabbitholes(Python, wget, curl) etc. 
2. KML script to create files on the hurrevac server has been completed- updated existing code in myexamples to point to new kml files. So far so good.  
3. Registered and became a member VALIS and GeoConVa.

**Feb 15, 2019**

1. Review Day - finished the Geoserver book.  Read and did the exercises in Ch 9- Rest Interace, Ch10- Securing Geoserver Before Production, Ch11-Tuning Geoserver, and Ch12- Help and Troubleshooting
2. Updated code in my branch to poing to new kml files on the server

**Feb 18, 2019**

1. Admin - spent morning catching up on email, organizing desktop, charging keyboard and mouse, and moving results from google searches to their proper places.
2. Started reviewing Open Layers 3 Cookbook Ch 1 and 2.  Created repo so i can quickly access the recipes.  
3. Finished excessive rainfall tools- there was a CORB issue - Michael forgot to add headers to the excessive path so KML were being blocked by the client

**Feb 19, 2019**

1. Finished Ch 2 - Working with Raster Data in Open Layers Cookbook. 
2. Started researching base maps with labels in English and gray scale maps - created the issue

**Feb 20, 2019**

1. Reviewed GeoTiff merge work I did a few weeks ago to prepare for 2PM meeting.  I was using the gdal_merge.py tool to merge serveral geoTiffs into 1 ImageMosaic. Using the tool its possible to create separate bands for each input GeoTiff as well.  I had also added a store to Geoserver with my results. 
2. Meeting with Boundless regarding the Storm Surge explorer tool.  It seems they have not made much more progress than I have.  They are using gdal_merge to merge together multiple GeoTiffs- issue is that it might not grab the greatest GeoTiff in areas that overlap - it might just take the last GeoTiff. Still a lot of work to be done on the UI side of things too. 
3. Pushed all my excessive rainfall outlook changes up to Keycloak and then Master. 
4. Started researching how to merge several geoTiffs together and get the max value.  It seems the Gdal_calc tool might be the better option here.  
5. I also found some info about styling GeoTiffs using OpenLayers and calculating between bands.  Somehow creating code/requests to 1 master GeoTiff (for each basin) that has every possible scenario as a band- mapping these parameter requests to the correct bands- and then returning the max value for each pixel that can then be styled on the client or using a SLD. 

**Feb 21, 2019**

1. Took a look at the wind probs optimized view I created in GeoServer with cql filter a few months back(Nov) - apparently Dib is having trouble getting the KML he wants returned correctly in Hurrevac using this view. I could find nothing wrong with the view so I'm thinking the issue might be on the consumer/data side of things. 
2. Discussion with Karen about Grib2 files and potential to incorporate them in HVX going forward- especially for wind probs. She sent me an email with a lot of introductory data and links to different software packages I need to download and get familiar with. 
3. Updated Boundless Server to version 1.1.1 and also installed the GRIB extension so I can use GRIB in Geoserver
4. Created a how to update Boundless Server doc so hopefully I can do it more efficiently next time. 
5. Organized my notes and to do list.  

**Feb 22, 2019**

1. Moved the Excessive Rainfall Outlook up the DataTree, changed name of 'Flood Outlook button' to "River Flood Outlook' and moved it to the River/Tides folder - all in the ConditionsController.js - pushed all these changes to master
2. Spent quite a bit of time getting two active buttons to show at the same time for the Watches/Warnings. User feedback wanted the capability to turn both layers at the same time. This was frustrating and I tried quite a few different things but the final solution ended up being quite simple.  I just needed to create a separate ToggleGroup for each button.  However I did learn quite a bit about the button properties in Ext.js and I even was able to create same logic with a regular button rather than a split button. 
3. Meeting with Boundless about StormSurgeExplorer- they settled on the gdal_calc tool to get the max value and are going to use WPS to do this processing on the geoserver.  They are currently in the process of making the user parameters dynamic in JAVA. 

**Feb 25, 2019**

1. Finished Watch Warning Button. Did some QC and then created pull requests to push up to master. 
2. Started JS30 class.  30 days of vanilla JS and 30 lessons. Day 1 was using key press listener to manipulate css and play audio- (drumkit).

**Feb 26, 2019**

1. Did Day2 of JS30 class.  I enjoy doing this first thing in the morning as it gets me into code mode and clears my head. Today we build a clock with minute, second, and hour hands.  
2. Corrected some issues with the WindSwathButton.  It was adding a blank icon when the split button was pressed.  Needed to change this to just show the initial button. 
3. Started taking a deeper look into GRIB2.  Looked at the links Karen sent me and started to download the degrib program.  This proved difficult as i needed to compile the code and its getting error during the build. I'll try to solve this problem tomorrow. 

    `'X11/Xlib.h' file not found`

**Feb 27, 2019**
1. Day 3 of JS30 - using CSS variables 
2. Worked on installing the degrib program.  Installed xQuartz- this allowed me to get past the X11 error noted above.  However, it then created some new errors regarding links.  After getting in touch with admin they told me this was normal and to run work again.  I did and got more errors.  They said this is normal and said executables should now be in the bin folder.  I need to follow up on this tomorrow.
3. I figured out how to create .shp from PostGis using the command line pg2shp command.  Example in the How To's. 

**Feb 28, 2019**
1. Tried to get degrib gui installed on my machine - but decided against it due to the complexity.  Easier to create a vm and download the windows.exe if i want the gui. Command line is working though. 
2. With Michaels help fixed the Amazon Tunnel - created an alias in my bash profile. 
3. Got working pgsql2shp script for AWS auroro database. Put script in How To and placed it on the wiki. 
4. Connected aurora database instance to QGIS.
5. Day 4 of JS 30. Array cardio.  Need to repeat these excercises. 


