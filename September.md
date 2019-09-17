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

1. created function to get highest surge value for each distinct direction for each object in the array
2. got bars to line up properly with bar chart group - needed to change height to 300
3. started working on filtering data when buttons are toggled

