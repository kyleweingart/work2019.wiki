**December 1, 2020**

1. Fixed issues with reports bug - pushed new branch - and created a a pull request to merge the changes.  Unfortunately the build on AWS Dev did not take - there is still an issue with the rows drawing too far beneath the column headers.  This behaviour is only noticeable in the AWS dev instance - my dev instance in AWS looks as expected as does my local dev enviroment.  Not really sure why this would be happening. 

**December 2 and 3, 2020**

1. After researching (and this took a long time) because the bug was very innocuous i finally solved the issue with the rows drawing too far beneath the column header. This was happening due to a small change in the css with the map extent pull request (it was affecting this unrelated pull request) - which was why different environments had the bug (they had the map extent changes) and others did not (no map extent changes)

2. After finding the error I fixed it and resubmitted the pull requests, etc. 

**December 7, 2020**

1. Did a code review of all of Adels time changes. Looked at the TOA wind timing graphics, etc. 

**December 8, 2020**

1. Research of all the Noaa web services we use - most are on the conditions tab in HVX 
2. Webinar with NWS DCEP regarding the potential rate limit they are going to place on requests and how it could impact users. 
3. Discussion with Karen and the team about the meeting and how we could potentially mitigate the issues. 

**December 9, 2020**

1. Reserached potential paid services that could replace some of the current WMS map services - found a few but need to see if I can get them to work using open layers, etc. 
2. Looked at some of the rainfall datasets - 3 day outlook, qpf and the different data products they use.  Started thinking about ways we could ingest and host on geoserver so we could server our own layers if needed. 

**December 11, 2020**

1. Added new project to openlayers_working - pulled latest QPF kml from NWS server and putt the static files in a new open layers project. 
2. Eventually got the kml served using open layers - i think this is the way we should do this in HVX going forward - need to create an injest comsumer process to grab this data as it becomes available and do some processing and then make it available to data.hurrevac.com - i can then use open layers client to grab and display the data
3. Need to get test data onto data.hurrevac.com and replace what is there now with this data in hvx

**December 14, 2020**

1. Used open layers to display all the QPF rainfall layers that exist in HVX.  This was all in KML and was relatively simple to get done. 
2. Started researching the QPE rainfall layers.  Grib2 and GeoTiff data is available for these - might be nice to combine multiple granule layers using geoserver and the image mosaic tool, and raster data souce in open layers like the surge layers. I need to do some more researh with this and prototype it out and get my local geoserver instance populated with the data. 

**December 15, 2020**

1. Added grib data (24, 48, 72hr) to the project.  Need to add as image mosaic with custom date dimension? and then use the raster source in open layers along with the color map to get multiple layers merged together to be symbolized correctly.  Need to build an SLD, etc. 

**December 16, 2020**

1. Reviewed creating the image mosaic and eventually created a new image mosaic store in my local geoserver using the grib data.  First I had to convert the grib2 to tiff using gdal_translate and then I had to update the coordinate system to 3857 using gdal warp. I also had to update the paths in the wgrib2 tool - previous path was pointing to version 9 and it was now version 10. To do this I had to follow the instructions on the following stack overflow: 

https://stackoverflow.com/questions/17703510/dyld-library-not-loaded-reason-image-not-found

**December 18, 2020**

1. More work with interval level mosaic instead of lists - still can't figure out correct wms request to get range of values
2. worked on rendering for total rainfall with multiple sources using raster source - updated totalDepth function, etc. 

**December 20-31, 2020**

1. Time off
