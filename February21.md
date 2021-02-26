**Feb 1, 2021**

1. Responded to GeoSolutions - sent them some sample data 
2. Tried to reproject the tiff that GeoSolutions said may have been causing problems (still no success)
3. Meeting with new team member Nikhil
4. Worked on the clip layers tool - almost done (need to clean up code and push to my dev environment for testing)

**Feb 2, 2021**
1. Back and forth with GeoSolutions and William Booth regarding the American Samoa surge geotiffs. Ultimately it was discovered that the datum being used by the geotiffs provided was not compatible with geoserver. We asked William to reproject the tifs into a suitable projection that is registered with geoserver. 
2. Worked on clip tool - figured out that i needed to add a class name to the basemap layer to stop it from getting clipped with orther tile layers. 

**Feb 3, 2021**

1. Meeting with GeoSolutions - updating Geoserver, migrating to 2.18, using s3 buckets to store GWS and raster data instead of EFS (less costly)
2. Geoserver Webinar - state of Geoserver 2021 - new features, etc. 
3. Got new .tiffs from William - configured and published in geoserver sucessfully. 
4. Updated webclient and api with new American Samoa data 

**Feb 4, 2021**

1. Talked to nikhil about the dev enviroment. 
2. worked on getting clip layer extent debugged

**Feb 5, 2021**

1. more work on getting clip layer tool debugged and ready for pull request
2. pull request for clip layer tool
3. helped nikhil more with his dev build

**Feb 8, 2021**

1. helped nikhil more with his dev build
2. made some changes to clip layer tool - got rid of symlinks, etc. 
3. Hindcast Controller review - issues with authentication, data not being on server, different browsers, etc. 

**Feb 9, 2021**
1. Worked on hindcast controller - added credential to the fetch request which might have solved the issue (hopefully) - still need some cross browser testing, etc. 
2. did some debugging of the two controller - text was not getting populated correctly

**Feb 10, 2021**
1. Hindcast controller - made some changes and made pull request - changes being built on dev for review
2. started looking into the two dateline layer wrap issue

**Feb 11, 2021**
1. Spent a lot of the day troubleshooting the hindcast issue. Got Patrick and Nikhil involved.  Ultimately it seems the issue is related to the keycloak congifuration - we should have a separate keycloak dev instance for dev authentication - so primarily the issue was a configuration issue not a code issue

**Feb 12, 2021**
1. Refactored the hindcast controller code so that fetch is no longer needed to get the file names. this required renaming all the files using a standardized file name convention and redoing the export click event logic. 

**Feb 24, 2021**
1. Looked into the issue with the TWO date line issue.  Ran into problems recreating the issue on dev - seems like dev geoserver is not returning results - i need to check the database and the datastore/layers in dev geoserver and figure out if the data is there and why it is not getting returned when requested thru WFS

**Feb 25, 2021**
1. Continued looking at the two - data is definitley not in dev databases.  Also comparing the two requests across dev and prd yields different timestamp params.  I need to look into how these timestamps get created and push the data from prd to dev to test. 

**Feb 26, 2021**
1. More looking at this two data error. I pushed all the data to the dev databases- but i'm still not getting any results in dev from the wfs request.  I started looking at geoserver and it looks like the store is a jndi(postgis) which seems to be different than the other similar stores. For testing purposes I could try to create a new layer in dev geoserver and then recreate the problem with that layer?  Or I could just create a dummy shapefile in QGIS and use that...