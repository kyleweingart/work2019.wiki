**December 2, 2019**

1. worked on the local WPS point report - built a new js project and got the WPS point report to return on click event
2. on Apache Tomcat updated the conf/web.xml file to enable Cors requests
3. started looking at TOA sample data provided by NHC for practice storm

**December 3, 2019**

1. finished the local WPS point report - working local implementation that returns cum and incremental data (2 different projects) for each storm type and hour when clicking on point
2. worked on implementation of Wind Report Summary by State- got click event to return json object - need to work on table and population of cells.

**December 4, 2019**

1. got table cells populated for the Wind Report Summary by State - used multidimensional arrays and a few for loops to get cells populated properly
2. started working on TOA - copied template and started migrating logic to new format

**December 5, 2019**

1. finished working on TOA - tables now populate with dates of all arrival times and departure times 
2. started working on an SLD for the TOA and TOD layers in geoserver - used new QGIS to create an updated SLD template. 
3. started to QA/QC the data - not sure if there is an issue with the different projections, the grib grid, etc - but it seems the repsonse data from my test prototype is not always what is expected. 