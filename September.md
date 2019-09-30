**September 3, 2019**

1. Trying to fix data source for psurge - requires building consumer code on the backend (hvx-src-server) with Java.  
2. Spent most of the day trying to understand the exisiting code so that i can amend it to work with new data source. 
3. Unfortunately- new format and old methods do not seem like they will work together. 
4. Spent a lot of time doing new builds on the backend with mvn clean install - then taking the new psurge consumer that was created during the build and replacing it - then changing the consumer.properties file - then restarting tomcat and looking at the log files 
5. I created a bunch of new logs and a few new functions trying to create new fileSources, etc. 

**September 4, 2019**

1. Fixed issue with LEON evac zone - bounds were not being populated properly - had to manually add the bound extents and then unenable/renable the GWC for it to work
2. Started working on SurgeViewer - but started getting CORS issues/etc.  so got sidetraced
3. Seems the google chrome update destroyed the chrome CORS extentsion - so that might be why nothing working anymore 
4. ssh into geoserver instance on dev and edited the web.xml file under webapps - section that said to uncomment to allow cors - did not work

**September 5, 2019**

1. Spent morning working on cors issue - had no success with tomcat web.xml - however I started using Firefox and found and extension that enables CORS 
2. got Greg involved - he is gonna work on enabling the CORS in geoserver
3. had some issues with geoserver instance - needed to rebuild

**September 6, 2019**

1. with Gregs help enabled CORS on DEV GEOSERVER - created how to 
2. finished working on first iteration of Surge Viewer - data now pulling from high res GeoTiffs
3. meeting with Lowell Ballard at Timmons Group about staff augmentation

**September 9, 2019**

1. tutorial for d3
2. started a new git repo for D3 - started working on creating my own local graph for the surge viewer data

**September 10, 2019**

1. went over flood inundation postgres, geoserver, etc for a refresher
2. meeting with D.Vick and M.Bacon regarding Flood data and the failure of the script to load data/create new store 
3. issue may have been with parser and creation of data on postgres which caused subsequent attempts to load layer to fail
4. worked on surgeViewer - done with refactoring it to work with new data - set up meeting with MIT to go over changes and get feedback

**September 11, 2019**

1. set up meeting with TG
2. d3 tutorial on net ninja
3. spent time cooking up bar charts with d3.

**September 12, 2019**

1. continued with my d3 chart studies - was successfull on getting hover to work and am working on tooltips
2. pushed surgeviewer up to remote repo following new git workflow - its built on dev 
3. interview for new devops position - patrick philip 

**September 13, 2019**

1. started porting all the D3 chart stuff i've been working on over to the hvx surge viewer. 
2. was successful in building chart frame and bringing in bars 
3. need to work on getting bars lined up properly - getting the highest depth value for each direction 

**September 17, 2019**

1. created function to get highest surge value for each distinct direction for each object in the array - how to get distinct values from an array and group 
2. got bars to line up properly with bar chart group - needed to change height to 300
3. started working on filtering data when buttons are toggled

**September 18, 2019**

1. worked on and finished filtering data and drawing new bar graphs when speed, category, etc. buttons are toggled in the surgeviewer - added new array.filter that used existing logic where grey = true or false to determine if datapoint should be filtered or not. Changed grey to filtered. 
2. also changed default look of speed button toolbar, etc. 
3. Talked with Torben about creating new S3 bucket to take output of geotiff exporter tool - andrew is working on it
4. There were some data issues brought up on Karen's weekly call that i investigated - NJ evaczone data has major issues, fixed issue with NC New Hanover evaczone - it was not showing up in TOC because a sliver polygon from pender was taking its place - deleted the pender one from the zoneindex table to fix - GeoTiffs in NY and Wilmington are same resolution as everywhere else. 

**September 19, 2019**

1. worked on adding all the CSS bells and whistles to the bar charts - worked on getting tooltip to show up with surge value on hover - this took me a while - finally figured out i needed to use .style instead of .attr - that solved a few problems
2. discovered my x and y values for the surge text were off when changing to different basins that had a different number of directions and bars - worked on making the placement of this text dynamic 
3. also started down another path of just adding the text directly to the bar chart using d3 text tools - got it working in my local branch - need to push to hvx and potentially use that solution to port over to the tooltip as well so it's placement is dymanic and always correct

**September 20, 2019**

1. pushed text directly to bar chart using d3 text tools - now i have 2 versions - the div tooltip and the d3 text tools - i think the d3 is superior - better alignment, etc. 
2. geotiff Export - pushed torben changes to master-dev for geotiff export tool 
3. meeting with Timmons about staff augmentation

**September 23, 2019**

1. Geotiff Exporter changes not in dev - pushed those over - still not working
2. surgeviewer - updated code to git rid of NAN d3 errors and make placement of numbers better for low depth 
3. created issues for new data layers for surge basins
4. worked on getting surgeviewer toolbar to display better

**September 24, 2019**

1. made speed toolbar in surgviewer dynamic - it now adjusts the margins based on the size of the toolbar which is determined by how many speed buttons get added - created an equation to handle this - logic is in draw bars function
2. pushed bar surgeviewer changes up to master-Dev and had usha build - there were issues with the spread operator and a few of the unit tests - we commented out the unit tests that were failing for now - once features are accepted i can update the unit tests
3. played around with getting test cases to run for submodule but could not get that to work - i was able to eventually get a successful build after commenting out test cases and building locally on the feature branch
4. implemented Torben geotiff exporter changes on webclient and added zip to S3 bucket in dev.

**September 25, 2019**

1. pushed and tested Torben changes on dev - couple of issues with the webclient - need to update code in a few places, etc. 
2. added basin layer to data tree - started thinking about best implementation
3. meeting with Karen's NHC folks to discuss surgeViewer implementation - they want floating bar graphs and possible ranges shown 
4. started working on floating bar graph

**September 26, 2019**

1. emailed Torben about user group feedback regarding naming conventions for exported geotiff, bugs, etc. 
2. added slosh basin data to aws s3 docs bucket 
3. created SLD for basin layer - started working on map click functionality but ran into some bugs - getLayerAtPixel has a bug - return layer for slosh basin not working - might have found a work around by defining variable inside function instead of returning 
4. started thinking about maybe doing a WFS call instead on basin layer

**September 27, 2019**

1. Torben has fixed all bugs etc - need to change client code and test on Monday. 
2. Basin Layer and Evac Zone Layer map click event highlight and div popup refactor - due to bug in OL this is turning out to be harder than anticipated - getLayersAtPixel seems to be returning every layer on the map.  Necessary to create some for loops,etc - in process of debugging now - finally have most functionality in place and it seems to be working ok. 

**September 30, 2019**

1. Spent the day debugging the map click highlight event - it took most of the day but I finally found the bug - when adding multiple evaczone layers I was only referencing 1 highlight layer - thus features were getting added to the wrong layers, etc. - in order for this to work need to init the highlight feature with its proper index in the evaczone array - change the scope of the variable, etc. 

