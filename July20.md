**July 1, 2020** 9 hrs 

1. switched WMS in Resources tab to use geowebcache url. 
2. meeting with Karen about upcoming work, state of the Geosolutions work, etc. 
3. troubleshooting the timing grid- might not make sense to have this anymore

**July 2, 2020** 6 hrs 

1. worked on QC for differences in the probabilistic timing report and the old report.  
2. built out a function to test the number of results of each report for comparison
3. added WMS get Map to see visualization of the underlying data
4. still lots of investigating to do - but is seems the visualization and the getInfo results are slightly different. 

**July 6, 2020** 8.5 hrs 

1. worked on new report for single location wind timing.  Created new view and controllers, click events, and event listeners. Spent most of the day getting click event on grid to fire the creation of a new report and handle the report configs(title, text, etc.). 

**July 7, 2020** 8.5 hrs 

1. continued working on single location wind timing report.  Created new WPS request with county filter and worked on format for return data.  Still need to add POI and massage out the format. Also need to look at some of Nathan's work and get this flushed out more.

**July 8, 2020** 8 hrs 

1. hotfix for the wsp_cumulative_2019 issue i discovered in the wind arrival report. 

2. single location wind timing report - added deterministic data request for counties, cleaned up the data format. 

**July 9, 2020** 10 hrs 

1. meeting with Sea Island to go over the processing of Nathans evac scenarios, etc. 
2. Single Location Report - cleaned up code and made all the functions dynamic so they can handle both county and poi data. formatted the data so minimal changes need to be made to the report structure(reusing the same report as the toa single location report)

**July 10, 2020** 5 hrs 

1. Single Location Report - refactored dataFormat function to handle request results more efficiently and sort results so they would be ingested properly into the store for the report. This report is now working for both points and county - still needs some QC checking and a few code changes for increased performance and readability. 

**July 13, 2020** 8 hrs 

1. Created Pull Request for Single Location Report - added tooltip and hyperlink to cell renderer. Also, fixed the issue with the filter returning no data when the Wind Speed Probablity data was not available
2. Started looking into some potential data issues.  Seems like I am getting different values when running the probabilistic wind timing report vs the detailed report - this does not make sense.  I was hoping I might have mixed up some statistical min and max values but that does not seem to be the case.  I need to look into this more tomorrow and perhaps send GeoSolutions a note.

**July 14, 2020** 8.5 hrs 

1. Worked on issue with intermediate advisory for Fay - switched all deterministic requests to use intermediate advisories
2. Fixed dateTime for intermediate requests in Detailed Timing report.
3. Started looking at the ST_ABBR + FIPS - made changes in databases and to geoservers - Va. Beach FIPS is not correct?

**July 15, 2020** 8 hrs 

1. Worked on changes to databases and investigated diffences between FIPS for Va municipalities stored in Hurrevac vs in our County_500k data.  FIPS codes
in our county data should be the ones used.  
2. Started updating Natan's UserEvacTimingScenarios report to use the new stcofips column instead of the location. 

**July 16, 2020** 8 hrs 
1. Updated all the CTZ files and the county_txt file to reflect changes to the FIPS codes in the Virginia municipalites. 
2. Also updated NYC Metro so all boroughs have the same stcofips code. 
3. Finished updating UserEvacTimingScenarios report to use updated stcofips col and handle NYC metro. Also did some debugging, etc. 

**July 17, 2020** 8 hrs 

1. Fixed title issue for POI in detailed timing report
2. Created pull request for new user evac timing report that uses stcofips for WPS request
3. Responded to GeoSolutions regarding data inconsisitency 

**July 20, 2020** 8 hrs 

1. Investigated to see if i could change other reports to use stcofips instead of title.  Unfortunatly the current logic in those reports needs the title return value to create the county name and state name columns in the report.  I would need to  have a lookup table with those stcofips codes mapped to the county and state or we would need to modify WPS to return more than just the the feature attribute that groups the values. (so i could still get title attribute) 
2. Did some QC on the Probabilities Report vs the Wind Probs report.  The two reports both use different data sources(vector vs raster) that have been transformed from the grib2. Seems like this is the primary inconsistency between the reports. 

**July 21, 2020** 9.5 hrs

1. More QC on the Probs reports - assinged GeoSolutions with issue of when it seems like the counties are getting missed by the HVX WPS request. 
2. Created new test project to compare different layers of the wind probs - i manually grabbed a layer from the nhc website for the wsp_probs for Dorian adv 32 - just grabbed the 120 hour message for 34kt windspeeds.  On first glance it seems that the two layers are slightly offset from one another.  
3. Research on how to create a grid from the rasters using WCS or WPS, etc. 

**July 22, 2020** 7 hours

1. Replaced and tested new jt-zonal-1.1.7.sis-fix.jar. This corrects the issue with filtered reports returning different results than unfiltered results. 
2. Helped Michael run the toa and wsp scripts to get the latest and greatest advisories that were not getting downloaded properly. 
3. More QC work - attempts to get new grid layer for newly warped geotiff files for wind timing. 

**July 23, 2020** 8 hours

1. Replaced new hvx-wps jar in Dev.  This jar fixes the missing counties issue in the probabilities report (King William, VA King and Queen, VA)- need to push to PRD. 
2. Quick fix to Make the Right Click context menu button for the Wind Timing Report always enabled.  
3. Quick Fix the distance error created by the clearance times report for intermediate advisories. 
4. Updated the wind timing report - created pull request with WMS call instead of WFS request - added new data to Dev Geoserver, etc.  I still need to push to PRD - requires a few config changes to data, etc. 

**July 24, 2020** 6 hours

1. Started the udemy python course - did a few modules, etc. 

**July 26, 2020** 2 hours

1. Started working on hotfix for hawaii international date line issue
2. looked at emailed example of Wind Timing data results that seemed to be slightly incorrect

**July 27, 2020** 10 hours

1. worked on fixes to zoom to function when a storm crosses the international date line
2. issue with Douglas 22 after my initial fix - troubleshooting and trying to understand what the problem is
3. issues with the new mapbox vector tiles - webGL was not enabled by default in chrome- this is also creating issues with other users 

**July 28, 2020** 8 hours

1. 2 pull request to hotfix the issues with Douglas - zoom/pan when storm track crosses the international date line and fix toa/tod reports when range of click event coordinate is outside of -180 to 180 
2. some QC work with the Timing Grids - noticing that the symbology,etc is not lining up with the returned values. 
3. timing grids added to dev and prd. 

**July 29, 2020** 6 hours

1. Updated Virginia Evac Zones, etc. 

**July 30, 2020** 8 hours

1. Review of Robin's code to interpolate a line between forecast points
2. Troubleshooting with Patrick to figure out why report requests were stalling in PRD. They eventually started working again but both probabilistic and timing reports were very tempermental.  
3. Hotfix with spelling discrepancy for counties in CountyEdges.  Quick fix to stop report from failing if there was no county edge data returned. 
4. Send message to GeoSolutions about the issue with WMS and WMSGetInfo not quite lining up as expected. 

**July 31, 2020** 8 hours

1. Hotfix for issue with context menu not showing when button is clicked (bug was introduced with update to code to fix toa/tod report for range outside of -180 to 180)
2. Responds to emails regarding WSP data - Matthew Green.  Did some research regarding this and found some potential bugs. 
3. Wrote to geosolutions regarding the bugs - seem WMS GetInfo and HvxValueAtPoint reports are returning different results when they should be the same. 
4. General monitoring of reports, etc. as Tropical Storm Isaih is headed towards east coast. 