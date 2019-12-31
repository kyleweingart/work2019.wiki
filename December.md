**December 2, 2019**

1. worked on the local WPS point report - built a new js project and got the WPS point report to return on click event
2. on Apache Tomcat updated the conf/web.xml file to enable Cors requests
3. started looking at TOA sample data provided by NHC for practice storm

**December 3, 2019**

1. finished the local WPS point report - working local implementation that returns cum and incremental data (2 different projects) for each storm type and hour when clicking on point
2. worked on implementation of Wind Report Summary by State- got click event to return json object - need to work on table and population of cells.

**December 4, 2019**

1. got table cells populated for the Wind Report Summary by State - used multidimensional arrays and a few for loops to get cells populated properly
2. started working on TOA - copied template and started migrating logic to new format

**December 5, 2019**

1. finished working on TOA - tables now populate with dates of all arrival times and departure times 
2. started working on an SLD for the TOA and TOD layers in geoserver - used new QGIS to create an updated SLD template. 
3. started to QA/QC the data - not sure if there is an issue with the different projections, the grib grid, etc - but it seems the repsonse data from my test prototype is not always what is expected. 

**December 6, 2019**

1. QA QC of the TOA grib dataset - after much work and looking at different results in QGIS, panolopy, WPS demo, etc I think I finally figured out the problem (still working on a solution). WMS data is coming in from .25 to .75 while WPS data was 0 to .5 - this and a shift in the columsn and rows caused issues when clicking on a grid and not getting the expected results. Added QA tools to the TOA open layer project - need to finish working on this on Monday. 

2. Got GUAM 2 data- need to start getting that through the pipeline

**December 9, 2019**

1. started pushing all the GUAM slosh data through the pipeline - pushed data to EFS, published layer in dev geoserver, created gu4_slosh dataset, updated API and webclient, etc. 

**December 10, 2019**

1. pushed all the GUAM high res slosh data to prd
2. added basin to locations data in dev and prd
3. put Guam geotiffs in  hvx-docs-1 server

**December 11, 2019**

1. checked all changes to dev with GUAM - base locations and surge viewer looks ok
2. final look at the QA QC dataset - spent some time trying to see if i could get the GRIB to shift half degree using the wgrib2 tool but I did not end up having any luck - seems what i currently have is about the best i can do
3. created a WMS get info for the TOA times as a sanity check - it is possible and fast to query the WMS using WMSGetFeatureInfo and it returns in the correct projections, etc. 
4. exported the county data out to my local geoserver to test the WPS area collection function on a large dataset - first it has to be in the same projection as the GRIB data - second it takes a while to return the reports. 
5. cleaned up and got organized. 

**December 12, 2019**

1. did some research regarding creating dynamic SLDs from max and min values in a geoserver coverage.  Seems to be a few potential options including an dynamic color map extension...creating the SLD on the client and sending it to geoserver with the WMS request(also using WCS or WPS to return all the pixel values)...or potentially optimizing the env variables in the SLD(which become a part of the WMS request), and finally maybe being able to use SLD min max functions to get those values from the data itself. 
2. looked into updating the geoserver version in our AWS environements - sent email to Andrew, etc. 
3. looked into cherry picking, etc in git in order to grab only specific commits in our dev environment and push them into the master branch so that prd builds only bring in specific features. 

**December 13, 2019**

1. cherry picked Guam webclient changes into prd and then updated war in prd 
2. researched what is necessary for Geoserver upgrades - created a folder with all necessary jar files, wps, etc. 
3. tried to push hvx wps jar torben made to our dev env - this did not work - blacklisted a server and created 404 errors

**December 16, 2019**

1. Updated Geoserver to Boundless version 1.2 

This was an iterative process - initially we tried to upgrade using the new 2.16.1 vanilla geoserver war with no success. This may have been because we did not add the hazelcast.jar located in the s3 bucket before restarting geoserver - there were lots of issues with the UI and folders not getting copies to different versions, etc of the geoserver instances.  

We then updated with Boundless Server war and everything seems to be working as expected.  We deployed using the hazelcast.war and also added the GRIB extension and the HVX_WPS.jar file created by Torben.  Everything seems to be working ok.  

However when i try to publish some new GRIB2 files i'm getting errors when trying to use the layer preview - Could not find coverage nhc:test009_227 Layer is undefined or does not exist. 

I'm not sure what is happening here - might need to investigate further - add the patches, etc. 

**December 17, 2019**

1. Detective work - trying to figure out why gribs are not being published successfully. Looked at log files without much luck- might need to use the Boundless Server grib extension instead of the vanilla geoserver extension - maybe it is related to the geoserver clustering? That needs to be reconfigured. Found and downloaded all the Boundless Server extensions, etc. 

**December 18, 2019**

1. geoserver upgrades - much of what we worked on is covered in the geoserver_upgrade log on the desktop 
2. started working on the TOA viewer - init commit, copied a lot of the logic from the surge viewer, etc. 

**December 19, 2019**

1. helped Patrick get all jars and versions together for final geoserver upgrade - we seemed to get all the clustering working, and everything else too. 

2. started working on toatod reports. initially tried to create a pop up window -(spent some time getting the popup to sit at right coordinate using mouse event, etc.) but then decided to use existing reports workflow instead

**December 20, 2019**

1. spent the day working on the toa/tod reports.  I settled on adapting the report workflow for the TOA data.  I currently have a non dynamic WPS request working and returning data.  Now I'm in the process of updating the code to process the data and return an array of objects with all the values and then populating those values into the table. 

**December 23, 2019**

1. spent day working on toa/tod reports- code is now returning an array of objects and populating data in the toa/tod table - still need to make everything dynamic and check on layers in geoserver

**December 30, 2019**

1. make the layers in the toa reports dynamic based on the current advisory and storm.  Started adding logic to handle WPS errors when requested data layer is not available (this is  happening with the 50 kt data) 
2. checked Mallory TOA data and noticed there were issues with the coordinate transformation - sent email to Michael showing him how to check the coordinates with gdal and wgrib2 

**December 31, 2019**

1. Completed logic to handle WPS errors when requested data sets do not exist (e.g - 50kt) - the code now makes 2 separate WPS requests - one for each data speed - and the error is now handled well with no obvious speed hit 
2. moved the order of when a few of the components get rendered - toptext, title, etc. 
3. started looking into additional bugs/things that need to be done
    1. disable report buttons when a single location report is the active tab 
    2. disable toa report button when TOA data is not being displayed
    3. updated the WindProb report logic so that it is similar to the toa report
    4. change description text, title text, data format, etc. 