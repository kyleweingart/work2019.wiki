**June 1, 2020** 8hrs

1. Created index for new TOA/TOD layers and WSP layers. 
2. researched what jars we replaced with the wsp processes in october
3. gave andrea our geoserver.war build - boundless version and all the prexisting jars we used as part of the wps build
4. listened to webinar about the past, present and future of the hurrevac

**June 3, 2020** 10hrs 

1. worked with Patrick to remove grib2 extension - removed all affiliated jars from each geoserver instance- once doing this the geosolutions wps processes worked more or less as expected. 
2. began refactoring the multiple location wind arrival report with the new WPS process
3. updated Andrea about ongoing work status

**June 4, 2020** 8.5hrs

1. continued refactoring the multiple location wind arrival report.  This including updating county500k to include a title attribute, and updating the logic to use the new wps process and return data format. 

**June 5, 2020** 7hrs

1. refactor multiple location wind arrival report - started working on POI - everything is working well.  There are still some bugs/logic fixes to do and some more testing.  Also some of the styling shows up on my local environment but not my dev environment. 


**June 8, 2020** 8hrs

1. submitted pull requests for both WMS Get Info examples of wind timing flags and single location reports using the new image mosaic toa/tod data. 
2. had to pull/merge lastest master-Dev which caused some issues - had to restart my dev webserver webpack. 
3. back and forth with Andrea about new WPS build, etc. 
4. organize

**June 9, 2020** 8hrs

1. Reorg of remote branches, etc. 
2. Started Refactoring Timing TOA/TOD report to use WPS 
3. Created table of all the reports and where we are with them. 
4. work with Andrea - deployed new WPS jar to DEV

**June 10, 2020** 9hrs

1. Finished refactoring the Timing TOA/TOD report to use WPS.  Needed to use Object.keys.sort() to get keys in the order I needed for the correct insertion into the table. 
2. Fixed some small issues with Timing Flag
3. Troubleshooting - Prod geoserver was running slow because Michael was deleting stores 
4. Created indexes on new tables TOA/TOD Michael harvested in PRD. 

**June 11, 2020** 9hrs

1. Refactoring the surge viewer - switched everything from callbacks to promises. 
2. Updated error text when surge viewer is used on leveed area. 

**June 12, 2020** 5hrs

1. Finished surge viewer - updated levee error message. 
2. Created 25 mile option for range markers.
3. Closed some issues/organized.
4. Net Ninja modern js class. 

**June 15, 2020** 9 hrs

1. Troubleshooting issue with surge viewer - ended up being an issue with the geoserver gluster mount on geo1 and geo2 in prd. Unmounting and mounting fixed the issue. 
2. Got shapefiles for NC evaczone updates from NC state. 
3. Started updating the nc evac zones. 

**June 16, 2020** 9.5 hrs

1. Finished pushing NC evaczones to dev and prd. 
2. Build new jar for WPS - this one has the group by and some other enhancements
3. Tested new jars - wrote back to Andrea, contacted Nathan,etc. - still some work to do here with different formats, etc.

**June 17, 2020** 8 hrs

1. Experimented with new data format groups feature - created new requests with different group dimensions, etc. 
2. Started implementing the new WPS into the Multiple Location Wind Arrival Report
3. Geoserver Dev blew up - issue with having all the data on gluster file system

**June 18, 2020** 8 hrs

1. Finished (mostly) implementing the new WPS Wind Arrival Report - updated the requests for POI and  County. 
2. Talked to Michael about the wind speed probs ref time issue - not in UTC. 
3. pushed changes to my dev instance - still need to do some testing, etc. 

**June 19, 2020** 10.5 hrs

1. Worked on debugging the POI in the multiple locaation wind probs report. 
2. changed order of reports in report dropdown
3. refactored single location timing report to get rid of wind probs, fixed majority of POI issues, n/a, etc. 

**June 20, 2020** 3 hrs

1. Resolve conflicts with Nathan's changes - lots of changes with different reports, etc. 

**June 22, 2020** 8 hrs 

1. Updated evac zone colors for Virginia. 
2. Updated tab report names. 
3. Watched webinar. 

**June 23, 2020** 8 hrs 

1. Built new WPS jar and tested in dev - works great, much faster reports. 
2. Deleted some old branches and organized - what is the state of everything i have been working on, etc. 
3. Webinar moderation

**June 24, 2020** 8 hrs 

1. Mutliple Layer WMS Get Info with OL - key is to add a feature count param.  Without this it will only return 1 feature.  
2. issue with kml for dolly adv 7.
3. webinar 
4. fixed issue with surge viewer - constants directions got overwritten in a merge. 

**June 25, 2020** 6 hrs 

1. Made an open layers example with the multiple layer WMS GetInfo request
2. Webinar monitor

**June 26, 2020** 4 hrs 


1. pushed all the wind speed prob data and cells back and pushed to my dev instance
2. updated the time offset params
3. made to do list, etc for Monday. 

**June 29, 2020** 8 hrs 

1. Researched vector tiles and the mapbox gl js library.  
2. Updated reports to have filters for WPS values less than 5%. 

**June 30, 2020** 8 hrs 

1. Went thru old issues and closed a few. 
2. Pull request for all the WPS changes - readd of all the values, etc. 


