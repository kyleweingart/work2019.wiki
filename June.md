**June 3, 2019**

1. Debugged Meow Explorer - recent changes I made to limit the selection of the speed, category, and tides introduced a bug that selected more params than necessary thus returning the wrong data. Fixed by adding onoptionchange function to each circumstance. 
2. updated tide url - Issue # 155
3. updated basins layers in Geoserver 

**June 4, 2019**

1. Worked on adding the option to add many different basemap layers to the map. 
2. Went into Iweb modules and created new cycle button with different options for different basemaps - only kind of got this working 
3. Having issues figuring out where/when to add new button toolbar/view for the new basemap options
4. OpenLayers 3 does not have a control for this and a lot of the documentation for third party layer swithchers is vague

**June 5, 2019**

1. New dev build - documented all steps in dev build how to
2. Created local project with ol-ext library and used the layer switcher to add various basemaps
3. Started working on new custom control for the layerswitcher in iweb modules - zoom level indicator is also a custom control that I am using as a boiler plate

**June 6, 2019**

1. Worked on custom control basemap layer switcher - dynamic HTML, CSS, JS to allow basemap switching
2. Created new divs with radio buttons for new basemaps- adding logic to change basemap source

**June 7, 2019**

1. Fixed issue with Chesapeake Bay in Surge Explorer - Chesapeake was mispelled in location.locations table creating the issue
2. Fufilled shapefile evac zone request
3. Worked on basemap layer switcher - now have working switcher with 3 different layers
4. Started investigating issue with autoselect from forecast button selecting multiple params

**June 10, 2019**

1. Worked on autoselect from forecast button - category and forward speed now only select largest/highest number - if necessary forward speed could be an average of all the selected values instead of the largest/highest number

**June 11, 2019**

1. QC/QA of autoselect tool then created pull request 
2. Updated symbology for excessive rainfall 
3. Troubleshooting with evac zone geowebcache in aws dev - not sure why layers are not drawing well and 400 is getting returned - might need to contact boundless for help
4. Updated FL evac zones with new regional based data

**June 12, 2019**

1. Took a look at the autoselect refactor - trying to find answer for forecast scenario that used the selectAllButtonClick that has been deprecated - https://github.com/seaislandsoftware/hvx-general-issues/issues/169
2. River gage url issue - changed layer to show:0 from show:1 fixed the issue
3. Troubleshooting GeoWebCache issue with Torben from Federal Planet

**June 13, 2019**

1. Continued helping geowebcache errors with Boundless
2. Figured out how to copy from remote server to local without proper permissions - need to chown after copying files to home directory on server
3. Disabled surge flag button when no meow layer
4. worked on levee SLD, etc. 

**June 14, 2019**

1. added levee and SLD to geoserver all environments 
2. created sql view for levee
3. worked on map layer switcher icon

**June 18, 2019**

1. wrote code in SurgeMeowExplorer to add levee layer when ms8 and tx3 basins are selected. 
2. found bug in disabled surge flag buttons - need to initialize/load the context menu view before adding surge layer else the buttons are undefined

**June 19, 2019**

1. finished code to add levee layer - fixed bugs in surge explorer with update and clear all
2. fixed bug with surge flag - added getDisabled function to contextmenu that checks to see if meow layer is displayed on map and returns disabled value on view intialization. 

**June 20, 2019**

1. Another day of bug fixes
    
        A. issue with surge flags drawing under levee layer - changed z index, 
        B. issue with meow explorer display map not working due to surge flag returning undefined
         - added handler to change undefined to 99
        C. issue with Update not being disabled when it should have been
        D. issue returning text of 99 - changed to return X

**June 21, 2019**

1. got postgis sql query for ST_Envelope working for basin
2. added levee layer to potential flooding toolbar - working on getting BBox with GetCapabilties to only return levee layer when it intersects returned flood layer

**June 24, 2019**

1. continued working on adding levee layer - got BBOX working and returning whether there is an intersect or not - need to expand code still 
2. fixed basin layer issue - for some reason estimated extent was not returning any values for several of the Meow tables

**June 25, 2019**

1. finished add levee layer - refactored code to do GetCapability request for one layer and return custom dimensions as well.  Now levee layer will only be returned if it intersects the flood layer and if one of its dimensions matches the advisory number. 

**June 26, 2019**

1. pushed levee layer changes to prd. 
2. started/finished working on issue # 179 - layers on the storm surge button were not getting removed when new storm was checked, etc.  I corrected the issue and changed the button behavior after pressing, etc. 
3. Started working on getting the Slosh basin listing reordered - concluded that it might be easiest to add a new order column on the API server side and reordering dropdown based on that. 

**June 27, 2019**

1. Finished getting SLOSH basin combobox dropdown reordered based on geography.  Changing code on the Server Side API was not necessary.  Instead I was able to do everything on the client - I created a new field named order and then populated the field based on the index of the orderArray and then used the sort method to sort on the new 'order' field- all code was in the SloshController - if we get updated basins and/or California basin soon it will be necessary to add new entry to the orderArray.  

**June 28, 2019**

1. Updated levee SLD - there is now  no fill
2. Worked on basemap layer switcher - updated icons, css, and look and feel of button