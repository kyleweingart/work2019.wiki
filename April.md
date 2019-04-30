**April 1, 2019**

1. Sick Day

**April 2, 2019**

1. Got surge explorer to work with new geoTiff raster solution - layers now being added to the map - still need to refactor additional MIT built in functionality

2. Meeting with Boundless for new solution to the Open Layers that fixes the symbology blending issue. They created a color map and added functions to the operations to fix the issue. Still some artifacts being drawn on zoom. Incorporated new code into HVX in dev. 

**April 3, 2019**

1. Reviewed why artifacts are being drawn on zoom/pan with new surge explorer. Found that functions are running multiple times.  Boundless thinks we could use a timeout/debounce to avoid multiple runnings. 

2. Picked up integrating new Boundless surge explorer solution with old MIT solution.  Can now display/remove maps, etc.  Need to work on update button. 

**April 4, 2019**


1. Worked on updating Collier County evac zone in Florida.  Took a look at the docs and refreshed my memory of the process- unfortunately the provided shapefile was corrupt so I'm waiting to get a new one.

2. Worked on surge explorer.  Update button is now working and everything is loading/displaying pretty quickly. Still need to work on export, config, and disabling some input parameter buttons. Also, need to get idea of authoritative meow basins - some locations are within multiple basins. 

3. Talked about Boundless contract, phase II work, possibly looking into Timmons Group for augmented staff 

**April 5, 2019**

1. researched good books for advanced geo, postgis, ol
2. worked on surge explorer - found where click events for the category box are occuring- came up with some ideas on how to handle 
3. added aws dev environment to postgis, etc. 
4. fixed windprobsoptimized view in sitevision instance of GS - it was only returning TS - should be good now

**April 8, 2019**

1. updated Florida Collier County evac zones in SiteVision and AWS Production - throwing errors in AWS Dev

2. call with David Vick and Andrew Sarver regarding storage of GeoTiff Meows in the cloud

3. Troubleshooting evac zone errors in AWS Dev- used REST API to delete layers - need to try again with script tomorrow

**April 9, 2019**

1. troubleshooting evac zone erros in AWS DEV (error persisting FeatureTypeInfoImpl). I reran the script and recreated the dataset in AWS DEV PostGIS - still same issue.  Also brought in another dataset - counties - same issue when trying to create a layer with this data. 

**April 10, 2019**

1. Clean and organize desk
2. List of projects in progress - on desktop
3. Went back and documented Grib2 windprobs - where I was, issues, etc - located in how to's
4. List of things to do
5. Worked on surge explorer categories buttons. 

**April 11, 2019**

1. Refactor new optimized Surge Explorer code from Willie into my local openlayers 
2. Dumped exercise windprob data from SV to AWS PRD database.  I documented the process in the How To Guides: CopySelectedRecordsfromSVtoAWS
3. Started pushing optimized Surge Explorer code into HVX. 
4. Meeting with D Vick - how to create data stores for the GeoTiffs in AWS and in geoserver. 
5. installed AWS CLI 

**April 12, 2019**

1. Finished pushing optimized Surge Explorer code into HVX  - this includes both Willie's 'optimized' changes and the updated category button click event that Dib and I worked on. 
2. changed TOA graphic label color, size, halo 
3. Meeting with Andrea at Federal Planet - go over details of contract, new direction of company, etc. 
4. Contacted Lowell at Timmons Group

**April 15, 2019**

1. pushed GA geoPDF to AWS PRD - updated how to's - need to run the scp command locally not on the server for everything to work. 
2. started testing D Vicks meow explorer data push process

**April 16, 2019**

1. updating new LA evaczones - use bash scripts and GeoServer Rest APIs to batch create, configure, and style new evac zones for LA. 

**April 17, 2019**

1. Started a bash script to use the REST API and psql to batch delete layers in Geoserver and PostGIS 
2. Pushed all LA evac zones to AWS PRD
3. Started troubleshooting why AWS DEV was not working - currently looking at the scripts and trying to run parts directly in the command line - may be some issues with the url in the DEV environment. 

**April 18, 2019**


1. Troubleshooting and fixed AWS DEV evac zones scripts - url was getting and extra /. 
2. Pushed all LA evac zones to AWS DEV 
3. Updated evac zone documentation. 
4. Fixed evac zone click event popup for LA evac zones - was undefined
5. Loaded and ran high res Meow GeoTiffs for AWS DEV env - 12 of the basins are now loaded and serving up data - 2 that we currenlty do have the data for are missing and need to be added. 

**April 19, 2019**

1. Pushed 2 remaining Basins into AWS PRD - unfortunately could not get them into AWS DEV - Andrew sent a message about what I need to do on Monday. aws env needs to be changed. 
2. updated all documentation on the wiki 
3. worked on the Meow explorer controller code to get everything working with new high res geotiff meow data in geoserver
4. pushed some data to SVSN geoserver instance - pv2 - to test since my core.config was still pointing to svsn geoserver and made it hard to test. 

**April 22, 2019**

1. Researched how basin layers get populated into the surge explorer - API call on line 112 of the slosh controller.  API code is at HVX-API/SRC/MAIN/JAVA/edu/mit/ll/hvx/api/rs/impl

2. created new layer loading mask for when meow geotiff layers are being added to the display

**April 23, 2019**

1. finished layer loading mask when layers are being added to surge explorer display
2. added new configs to aws cli using keys and secret passwords- followed Andrews email from Friday April 19
3. added, published, and configured the two missing basins in AWS DEV 
4. investigated basins and how they are used in HVX.  We have two different flavors of basin data in prd - one in location.locations where locationtypeid=1 and one in basins.basin.  They are different but both are used in the application for api calls, to populate lists, or to create WMS urls. 

**April 24, 2019**

1. new Dev Build - followed greg video again - some good info about the API and server build in the video as well - only should take about 15 minutes or so once accustomed to new process
2. watched HVX architecture video from Greg - should finish - got 50 minutes into the video 

**April 25, 2019**

1. helped kindof Dib with new build 
2. watched the remainder of the HVX architecture video from Greg - first part focuses on webclient and how the data is loaded - lots of discussion and demo of the model, stormcontroller, advisories, etc. - second part focuses on the backend, the api's, and the consumers process with emphasis on Apache Camel and how it is working behind the scenes to poll nhc website, parse advisories, and create object to put into the database
3. more research on how the basins are populated into the SurgeExplorer - it seems that the SloshController handles the initial creation of the basin data store and interacts with the API to get/create the data from the column names in the slosh schema in the database - then when you select a basin it returns the data for that specific basin and updates/creates a new view using that basins data store data. 
4. spent some time trying to change the database to change the basin data store with no luck - ran out of time for the day 

**April 26, 2019**

1. figured out that you need to restart tomcat webserver when you oint the core.properties config to a different server
2. Ninja REST API tutorials with MongoDB, NodeJS, and Express
3. installed new Postman and started making CRUD/REST requests to the HVX API

**April 29, 2019**

1. Java treehouse tutorials

**April 30, 2019**

1. Javascript Callback tutorial treehouse
2. Javascript Async tutorial treehouse
3. Research into the potential flooding tool - geoTiff - need to use OL Raster Source or Geoserver to serve the data. Start testing various approaches tomorrow. 