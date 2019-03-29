**March 1, 2019**

1. Array excercises with JS30.  Map, Sort, Reduce, Filter. 
2. Review of Grib2 data, and started the tutorials in the degrib tool. 
3. Grib2 Research- need to install new program to work with Grib2 data
4. Found great tutorial regarding spatio-temporal data in Geoserver- start it on Monday.

**March 4, 2019**

1. Day 5 with JS30 - animating panels
2. Installed wgrib2 using clang install
3. Started researching NDFD Grib data and using the wgrib2 tool to create grib data, etc. 
4. Created a few data stores in Geoserver with degrib data I created. 

**March 5, 2019**

1. Day 6 with JS30 - search list 
2. created virtual box vm for windows
3. installed degrib on the windows vm
4. worked with the degrib gui 
5. talked to Karen about data we are using in HVX - windprobs from NHC | also reports 
6. started the geosolutions spatio-temporal class for geoserver

**March 6, 2019**

1. Reviewed how windprobs were implemented in HVS on the front end in the toolbar. 
2. Attempting to prototype this implementation using different data such as Grib and potentially changing the data model - created new js project, etc. 

**March 7, 2019**

1. JS30 - more array functions
2. Meeting with MIT about User Preferences - where to show in UI, how to save in database - currently text but might be able to store as json.  Also some discussion of windprobs in Grib2. 
3. More work on local prototype of grib 2 project. 
4. Need to research why switch case was not working properly - it was always using default. If..then worked find.  Also curious to research if you can't use numbers as key in object key value pair. 

**March 8, 2019**

1. Worked on prototype of Grib2 project
2. Finished all the WFS requests for Michael advisory 11 storm 
3. Finished WMS requests for same storm - took me a minute to figure out how to use the viewparameter property correctly in Openlayers with the Geoserver SQL views
4. Working on checkbox logic- adding and removing layers.

**March 11, 2019**

1. Finished checkbox logic on adding/removing layers in my Grib2 project
2. Worked on getting Michael Advisory 11 into Geoserver as Grib2 file - 6 layers available for publishing - but some of them throw errors when trying to publish 
3. Did troubleshooting to find out why there are errors - did not come to any good fixes 
4. Worked on new SLD for Grib2 - need to download a grib2 image viewer and find some grib2 tutorials for geoserver

**March 12, 2019**

1. JS30 - dev tool tricks
2. wgrib2 tutorials - messages, extracting small datasets, etc. 
3. Downloaded some grib2 Viewers - panoply, etc. 
4. Troubleshooting errors in Geoserver with serving Grib2 files

**March 13, 2019**

1. JS30 - checkboxes
2. In depth look at .grb files - figured out that gribs with 2 differnt categories in WIND throw errors in Geoserver - however if you export out only 1 category it works ok
3. Exported grb to csv - brings in all the records from everything
4. Need to think about ways to model the data - could be different tables in databases for front and back end, etc. 

**March 14, 2019**

1. Added grib files served through geoserver to my open layers project
2. Researched where/how MIT ingested the gribs files into PostGIS
3. Researched using time dimension in Grib files with Geoserver
4. Having issues making WMS calls using different time dimensions- currently i only get the default returned

**March 15, 2019**

1. Still banging my head trying to get time dimensions in Grib to work.  
2. Tried about every combination of different ideas i could think of to troubleshoot with no success. 
3. Need a better guide/tutorial
4. Was able to get mosaic of tiff data to work with time dimension using the geoserver tutorial. 

**March 18, 2019**

1. Organized/Reviewed all my geoserver/grib research
2. Downloaded data used by tutorials - need to find a proven Grib source
3. More testing of grib and geoserver - still same issues
4. Worked on Surge Explorer - brought in David Vicks work locally and made connections to the surge data through GeoServer - in process of OL3 refactor.

**March 19, 2019**

1. Meeting with David Vick at Boundless to discuss implementation/work he has done with the Meow Surge Explorer. 
2. Issues refactoring his work from OL5 to OL3 - we eventually figured out that the code in OL 3 needed to be pointed at a source instead of a layer. 
3. Discussed if he could take a look at some Grib2 data to help me. 
4. Researched meow explorer. 

**March 20, 2019**

1. QC of MEOW Explorer from David Vick. Looks like it is not complete. We are not getting expected results returned. Instead it is returning the first image in the array rather than the max value of each pixel of each array. 

**March 21, 2019**

1. More QC of Surge Explorer- created small subsets of the tifs with gdal tanslate. I think there are issues with the getMaxPixel function and operation in the raster layer. 
2. Started working on gdal_calc.py - unfortunately when trying to run the python script i get errors saying it can't find the osgeo module.  I've tried pointing the PATH in my bash_profile to the module but no luck so far
3. Discussed psurge tool with Karen- new tool that will bring in tifs from image mosaic

**March 22, 2019**

1. Managed to get gdal_calc.py up and working. Used info found in the following Stack Overflow: 

    https://stackoverflow.com/questions/1538725/cant-import-gdal-in-python

Namely I just needed to add PYTHONPATH variable in my bash profile to point to where the python gdal bindings were stored. 
Additional info on how to run the script can be found in the How to Guides. (my desktop)

2. Ran gdal_calc on a few input rasters and compared results. Default behavior is not desirable. No data values are returned instead of max in instances where one raster has no data value and another does not. I was able to figure out a solution but there might be a more elegant way to do it.  This is documented in the How to Guides. 

3. Added new .tif to an existing imagemosaic store in Geoserver using the Geoserver Rest API.  Adds new value to the index. This is documented in the Image Mosaic how to doc. 

4. Wrote a lot of documentation. 

**March 25, 2019**

1. OL Cookbook Ch 3 Vectors
2. OL Cookbood Ch 4 Events
3. Conference planning

**March 26, 2019**

1. Va GIS Conference

**March 27, 2019**

1. Va GIS Conference

**March 28, 2019**

1. Researched how to get gdal_calc to work on the back end or on the client side with npm package. Seems it really is bes to to run as script on the server - unfortunately this creates storage issues and geoserver config issues with the newly created raster. Namely you need to configure in geoserver and store somewhere. 

2. Another David Vick presentation.  This time the data looks good but the styling is not complete.  Current solution blends all the input rasters together and creates interesting symbology. 

**March 29, 2019**

1. Spent the morning researching/investigagting MIT MEOW Explorer logic
2. Started refactoring the code to work with our new GeoTiff solution - currently I can console.log all the user input parameters. However when I tried to create the raster source and layer I had some issues because the function getting the params (validateParams) was being called after the raster had been created. On Monday I need to go back and refactor this code so raster is created after params. 