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