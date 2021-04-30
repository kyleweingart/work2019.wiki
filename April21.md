**April 1, 2021** 

1. Worked on issue with 0-1 bins on the storm surge blender.  Updated Color Map and getDepth function to process new values made in the SLD. 

**April 2, 2021** 

1. Pull request/clean up for storm surge issue. 
2. Started migrating conditions layer sources to new web paid web services. 

**April 7, 2021** 

1. Meeting with Karen to go over new MOM data and ideas on how to integrate into MEOW explorer, etc. 
2. More work on integrating the AERIS layers into the map - updated legends, etc. 

**April 8, 2021** 

1. Finished work on migrating satellite and radar to the Aeris layers - updated attribution, renamed, etc. 
2. Started updating SC evacuation zones

**April 12, 2021** 

1. Added new MOM Slosh to Geoserver - had some issues with regex so working on getting custom dim to work properly.  
2. Finished up all the SC evaczones.

**April 13, 2021** 
1. reworked the regex and republished mom layers 
2. added new legend entry and debugged. 
3. still need to add additional layers - hispaniola, pr, guam, etc.

**April 15, 2021** 
1. Worked on incorporating the mom layers into the meow surge explorer 
2. Created new button, and modified legend, etc to work with moms

**April 19, 2021** 

1. more mom work. cropped usa mom up into basins - pushed to Dev GEoserver, etc. 

**April 20, 2021** 

1. MOM explorer work. Fixing issues with surge mom explorer - debug legend, different button actions, surge flags, etc. 
2. Meeting with Karen

**April 21, 2021** 

1. Finishing up work on the mom explorer.  Got surge flags to work with MOM layers, default categories for Moms for FL, etc are fixed. Export is working. 

**April 22, 2021** 

1. Finished work on Mom Explorer and submitted pull request - pushed all the data to PRD geoserver
2. Enabled hindcast view in prd and submitted PR
3. Fixed firefox bug from Aeris weather layers getTimeStamp.

**April 23, 2021** 

1. updated layers in resources tab with Karen's new changes.
2. updated nf1 Slosh data in DEV and PRD geoserver
3. started implementing additional requested changes in slosh explorer from Karen's emails.

**April 26, 2021** 

1. Fixed issues with Hindcast Data in PRd - Michael had to rerun the script with updated changes in PRD
2. pushed name changes in slosh explorer

**April 28, 2021** 

1. Started adding logic and radio buttons to the surge explorer. Spend some time trying to do it in d3 and extjs but ultimately dynamically injected using vanilla javascript. 
2. looked at North Carolina evac zones and fixed bug introduced with addition of mom category to resource layer

**April 29, 2021** 

1. More work with surge explorer and radio buttons - working out some bugs/issues with the radio buttons and logic

**April 30, 2021** 

1. More work with surge explorer and radio buttons - updated radio button not to change when updating basin, updated default behavior of the buttons created with d3 for color and text depending on which radio button is checked. On Monday need to clean up all the code and do some testing, then merge and do a pull request. 