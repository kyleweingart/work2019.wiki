**August 1, 2019**

1. Worked on and solved POI issues mentioned in journal from July 29.  Solution as follows in PoiController handleUserPoiResponse function: 

    ```javascript
             if (store.loadData) {
                var i = store.getCount();
                var loadCount = store.loadCount;
                if (loadCount <=1 && i === 0) {
                  store.loadData(rec, false);
                } else {
                  var length = rec.length;
                  var model = this.getViewGridpanel();
                  var selModel = model.getSelectionModel();
                  for (i; i < length; i++) {
                    store.loadData([[rec[i][0], rec[i][1], rec[i][2], rec[i][3], rec[i][4], rec[i][5], rec[i][6], rec[i][7], rec[i][8]]], true);
                    selModel.select(i, true);
                  }

Tricky part was finding a property of the store which would signify first load - loadCount and then figuring out how to use the nested array to load data into the data store properly. 

2. Came up with solution for refactor of graticule style function - need to add map property to each graticule feature and refactor using that property if statement for fill values

**August 2, 2019**

1. Tested code changes above - had to change loadCount in if statement - now everything works as expected. 

2. Refactored graticule to update text label fill and stoke in the stylefunction when basemap change event is fired. 

3. Updated basemap layer swithcher with new images and descriptions. 

4. Tested all changes in dev - gave green light to push to prd. 

**August 5, 2019**

1. Updated SLD for VA evac zones. 

**August 6, 2019**

1. Tutorial on REGEX expressions in JS by the NEt Ninja
2. Meeting with D Vick regarding the export Surge GeoTiff project
3. Started building local API/Server so I can start testing and working on server side code

**August 7, 2019**

1. Worked again on getting API server up and running - still having some issues
2. Pushed a lot of data to local dev using pg_dump, psql
3. Watched greg video on front end - can use require('hvx/modules/Model') in commandline to debug and test 
4. Singletons, etc ?

**August 8, 2019**

1. Troubleshooting issues with the Server Build. 
2. Reinstalled Postgres and Tomcat - still might be pointing at old jdbc files? 
3. Need to purge all old postgres files? 

**August 9, 2019**

1. Server Build is done - there was a slight typo with the hvx-db.properties file causing all the issues
2. Documented everthing i did to get the build up 
3. changed/added pw to get access to tomcat manager app

**August 13, 2019**

1. Watched Greg video on frontend/consumers/api
2. David Vick export GeoTiff functionality - merged his changes with mine on the front end. 

**August 14, 2019**

1. populated local database with slosh data - meow explorer now works
2. watched Greg Video on back end

**August 15, 2019**

1. reviewed full stack developer roadmap - started plan to build an app and learn new tech
2. basin location data - pushed basins with no overlap into dev and prd environments - where locations.location typeid = 1. 
3. reviewed backend/frontend code that uses this data to display basin data thru geoserver - it is still somehow populating locations window with the wrong name in certain edge cases e.g. New Iberia 

**August 16, 2019**

1. reviewed d3 library - ideas for surge viewer refactor
2. worked on surge viewer - created functions to utilize new data from basin geotiffs.  At the moment all data is being pulled from an API - refactoring to use WMS getInfo request from geoserver. Several issues that will need to be solved: 
      1. basin abbr not available 
      2. old basin data part of API
      3. enabling/creating buttons
      
**August 19, 2019**

1. updated MD evac zones - need to update docs with updated data still and push to prd.  There were some issues with baltimore city vs baltimore county - so I just combined the two. 

**August 20, 2019**

1. updated docs and pushed all MD evac zone data to prd 
2. added SCP (Southern California) basin to DEV and PRD - created new table scpmeow_agl_l for button config in meow explorer - updated abbrtoName has map on server side to include California. 

**August 21, 2019**

1. corrected sliver polygons with some of the MD evac zones - Talbot, Queen Annes, Calvert
2. fixed issue with fema zones in geoserver
3. updated basins in locations table 
4. started working on logic for S. Cali slosh basins

**August 22, 2019**

1. added all logic for button configs, etc for S Cali slosh basins - everything is looking good in dev and ready to be pushed to prd
2. started working on basemap button appearance

**August 23, 2019**

1. finished basemap button restyle
2. pushed geotiff export button to dev - still need some work done then need to hook it up
3. worked on surge viewer - got api call to return all basin data - now working on isolating cols for wms get info calls. 

**August 26, 2019**

1. worked on surgeViewer - isolated all columns for WMS get info parameter calls 
2. worked on returning object with surge depth and all surge parameters such as speed, dir, etc - did this with a combination of regex and string.split. 

**August 27, 2019**

1. Surge Viewer - worked on creating the existing graph with the new data || also experimented with changing graph layout/look and making everything dynamic based on input basin parameters 
2. played with d3 

**August 28, 2019**

1. Meeting with MIT - topics included git workflow and unit testing 
2. continued work on surge viewer - finished surge viewer with no graph or cosmetic changes - just the data - fixed bugs with error message, etc. 

**August 29, 2019**

1. updated il3 surge basin data provided by William Booth of NHC - fills gap in Georgetown County, SC. 
2. meeting with Turben about geotiff exporter 
3. worked on surgeViewer - optimized data, made tide buttons dynamic, working on layout

**August 30, 2019**

1. surgeViewer - get buttons to resize, etc for Boston, South Florida basins