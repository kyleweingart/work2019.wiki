**March 2, 2021**

1. meeting with Karen, Patrick, and Adel to go over current work, etc. 
2. worked on the issue with polygons not drawing correctly over the international date line

**March 3, 2021**

1. continued work on the issue with polygons not drawing correctly over the international date line - finally came to the conclusion that the source data alredy had the 'stretching' built into the feature geometry and it was not actually an issue with open layers rendering. 

**March 4, 2021**

1. exported shpfile of basins for NHP
2. helped Nikhil with some core.properties issues. 
3. code review of the iwebmodules/webclient code merge. 

**March 5, 2021**

1. Troubleshooting issue with clip tool basemap layers and print/export breaking - this only seems to be happeining to me?  After much back and forth with Karen, myself, and Nikhil I went back and added className = ol-layer to the basemap layer.  

**March 12, 2021**

1. Updated sources for new self hosted QPF kml data.  Created new function that parses XML to get the correct timeStamp for the Legend Display. Still need to update opacity and clean up. 

**March 15, 2021**

1. pushed all the QPF data to my dev instance, created pull request, etc

**March 16, 2021**

1. meeting with the team
2. started working on issue with status bar showing standard time

**March 17, 2021**

1. Finished working on the standard time issue but ran into problems with the build - spent time troubleshooting build issues, etc. redid the work, created new branch, etc

**March 18, 2021**

1. Contintued to have jenkins issues - cleaned up my weingart-dev branch and started fresh and attempted to build - seemed to work 
2. Work on issue with abbreviated custom time zone in user settings. 

**March 19, 2021**
1. Work on issue with abbreviated custom time zone in user settings. I'm spinning my wheels at this point. Attempted to do what I wanted using a filter on the data in a store...but this created odd behaviors in the combo boxes.  I also tried to just add and remove the data from the store but this is causing some issues as well.  

**March 22, 2021**
1. Took a look at the SLD for surge.  William Booth found some interesting behavior that i investigated.  I think the SLD needs to be updated to use interval instead of gradient - seems values are going into the wrong bin at times.
2. Make getTimestamp request async. 

**March 23, 2021**

1. Meeting with Karen and Nikhil
2. Finished making getTimestamp request async and created pull request

**March 24, 2021**

1. Did some final investigations of the surge SLD.  Changed color ramp to interval and made some adjustments in the entries to force values into the correct bins. 
2. Investigated issue with Wind Probs Report not working correctly with POIs.  Found that the API expects the data in 4326 and it was being given as 3857. 

**March 25, 2021**

1. Cleaned up Wind Probs Poi issue and submitted pull request. 
2. Went back to working on the user settings time zone label - think i solved the issue with the bug -  need to push to my dev env and test tomorrow. 
3. More issues with MEOW explorer. 

**March 26, 2021**

1. Finished user settings time zone and submitted pull request - made some more updates after review. 
2. Meow Explorer - created new branch and started investigating.  

    To Do next week: Meow Explorer, new imagery sources and legends, other outstanding issues.  Write up for geoserver regarding meow blender and moving it to the back end. 

**March 29, 2021**

1. Finished with time zone label bug - Added 'L' to default user profile. 


