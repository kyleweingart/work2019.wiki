**November 1, 2019**

1. Surge Viewer API - finished changes to surgeviewer logic for finding basin.  I changed it so the clicked coordinates now must be inside the basin for a basin to be returned - previously it was using the centroid to find the closest basin to the clicked coordinates 

2. To test i created some log.info messages in the tomcat api log file then rebuild the server and replaced the war file - these worked well and allowed me to get to the root of the problem

3. Had to update the client side code to handle a 204 response(null) 

4. updated the basin layers in resources - removed the basin layer that was not clipped - after discussion with Karen we decided that one layer was enough and would limit potential confusion. 

**November 4, 2019**

1. Attempted ansible playbook dev install - initially install did not work - failing on build pom modules in webclient - this does not make much sense because patrick was able to build without issues. Continued to have other issues whenever i tried new builds - rabbit would not install, etc. 

**November 5, 2019**

1. Found config files (secrets) for Timmons build and deploy
2. Started experimenting with Ubuntu web build - installed a few programs, VS Code, pgAdmin, etc and created tomcat manager user and stopped started tomcat and changed core.properties file to point to sea island api, geoserver,etc. 

**November 6, 2019**

1. Spent most of day learning mocha and chai - read docs, watched videos, studied other unit tests in hvx
2. Created new unit tests for surge viewer

**November 7, 2019**

1. researching and learning about WPS 
2. meeting with Timmons regarding new builds and elastic beanstalk and the jenkins server to manage the CI/CD pipeline

**November 8, 2019**

1. worked on WPS requests - reread, read new goeserver books on WPS
2. worked on curl request, etc using demo WPS request builder - see WPS folder on desktop for results
3. started refactoring SurgeViewer to use WPS

**November 11, 2019**

1. finished refactor of SurgeViewer with WPS - slower than WCS but good exercise for how WPS works
2. helped Chaz get set up with his dev environment, etc. 
3. Started looking at the wind prob reports and the current implementation to get ready for David Vick meeting 

**November 12, 2019**

1. Review of WPS - took a look at geoscripts and the Mastering Geoserver book - attempted to install Python scripts so you don't have to develop in java, etc. 
2. Meeting with David Vick - need to get with him to finalize GeoTiff Export Code, pipeline, WPS 
3. started working on Final touches of surgeviewer

**November 13, 2019**

1. set up meeting with D.Vick
2. spend a lot of the day on trying to figure out the layout of different components, etc using extjs - a lot of it seems very confusing to me and combined with no css or wrapped css i'm often not sure what the best way to do things is - seems like when i change one thing something else always gets changed. 

**November 14, 2019**
1. meeting with D Vick - we installed celery and started making changes on the geoserver ui but then we needed to change some front end code and deploy a new war on dev so we had to stop
2. spent more time on layout for the basin label - made some progress but still frustrating downhill cascading affect. 

**November 15, 2019**
1. GeoTiff Exporter - this has mostly been completed on DEV - still some outstanding issues with gunicorn, updates to terraform, etc to go over before pushing all changes to prd. 
2. surgeviewer - created function to update location of basin label depending on length of speedToolbar, etc. - should be working now but still need to do some testing, etc. 

**November 18, 2019**
1. Finished all updates to surge viewer - hidden now works as expected, coordinates show for all rightclicks event if there is no surge data, created new unit test, checked sj5 basin for i1 issues
2. set up meetin with Vick and Bacon
3. updated geotiff exporter text, buttons, etc. 

**November 19, 2019**

1. meeting with David Vick and Michael - we discussed the GRIB2 data pipeline, Flood Inundation, etc. - realized need to create image for all these tools so they dont get cleared out on server rebuilds, etc. 
Michael is working on finishing up the GeoTiff exporter daemon job with celery and the Grib pipeline 
2. finished ui code for new geotiff export buttons, text
3. started looking at Torbens WPS process - grabbed script, etc. and started trying to use the custom WPS calls locally to get data - no luck so far 

**November 20, 2019**

1. emailed David Vick about issues with the WPS process - he thought it might be a missing patch - waiting to get some more details. 
2. meeting with M Bacon, etc to talk over Grib Pipeline, imaging existing python scripts going forward, and the geotiff exporter. - sometimes M gets off on tangents and you need to steer him back or he just seems to add more complexity to the problem. anyways we decided to set up a new ec2 instance outside of the terraform builds that will always be listening and ready to run script to bring data into geoserver. 
3. started AWS cloud practicioner course - finished 2.5 modules 

**November 21, 2019**

1. Spent day going over the AWS Cloud practiconer course - finished a few of the modules dealing with Route53, AWS services, etc. balancer, scaling

**November 22, 2019**

1. Worked with David Vick to get the WPS point reports returning data - he gave me some new .jar files and some new data and eventually we were able to get everything we needed up and working.  
2. The WPS county reports are not returning any data - initially i thought this was because the sample data was not near the US but I then downloaded a dataset for Dorian and it still was returning an empty JSON dataset. 
3. Spend a lot of the day troubleshooting the WPS county reports and trying different things to attempt to get some returned results with no success. 
4. Started working on TOA grib data as well - i think initially this will be a simple WPS/WCS call to get data at particular XY.  Need to convert from epoch time to date. 

**November 25, 2019**

1. Found new grib2 command that will convert grid in grib2 data from 0 to 360 to -180 to 180.  This allows the WPS report processes to run successfully without having to subtract 360, etc. (will need to add this to scripts)
2. Ran the wps county reports sucessfully with the new data that had been converted to -180.  
3. Command is in WPS folder under gdal warp and is also mentioned in tricks in the wgrib2 documentation

**November 26, 2019**

1. installed GRIB2 plugin on dev geoserver - needed to put the jars in the geoserver/WebINF/lib folder in all 3 instances of geoserver(ui included) and restart tomcat not as root user
2. started local project for wind wps reports 
3. created doc of outstanding things that need to be done after Thanksgiving. 