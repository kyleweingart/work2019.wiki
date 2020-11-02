**October 1, 2020**

1. More work on forecast window ol implementation - i'm still having some smallish issues trying to figure out how to resize the popup window - css resize does not work. Also there are some strange hover cards that show up when you click the buttons and cards - i spent some time trying to debug and figure out where they are getting added but withoug much luck - they seem to be extjs related maybe?

2. worked on PR evaczones - initially i thought i would need to update the API/Database to treat PR as a state but that was not the case. PR was already in the database state table as needed so i just had to follow the usual proecess - although i had to add many new zones to the indexzone table and figure out how to type in Spanish. 

**October 2, 2020**

1. finished PR evaczones - data has been updated in both dev and prd
2. started working on the changes Karen requested for the forecast window (for now i'm dumping the open layers popup approach and finishing up the initial extjs window approach).  Switched out the title and started working on changing the locaiton of the tool to the iweb modules weather tool. 

**October 5, 2020**

1. Finished forecast tool - created map interaction when user clicks on the 'weather' button. Submitted pull request on iweb modules and webclient. 
2. Investigated issue with PR - some gaps in data due to invalid geometries.  San Juan and some other areas got thrown out. Started working on new approach to add all PR at once rather than slicing them into different admin zones/counties

**October 6, 2020**
1. Finished reloading the Puerto Rico evac zones - only 1 checkbox for all of PR now. 
2. Started working hindcast

**October 7, 2020**
1. Hindcast work - got the basic application workflow done. Added some test data to my  local geoserver, etc and got everything working. Started working on a way to dynamically populate combo box stores with data from WMS Get Capabilities request. 

**October 8, 2020**

1. More work on hindcasts functionality - added promises to get storms list from the API and the dimensions from the get capabilities.  Now I need to map the hindcast stormIds to the stormsList and pull all the data and then load the results into the combobox. 


**October 9, 2020**

1. Finished a lot of the hindcast. Added init functin that maps the stormIds to the stomrms list and loads results to the combo box. Also added the sort order of the combo box and display with both name and year and started cleaning up. 

**October 12, 2020**

1. spent a lot of time trying to get the extent of the added hindcast layer granule so i could zoom to the layer after it is added.  unfortunately it seems that getting the extent of an image mosaic granule is not very easy.  i spent time with the tile url functions, after render events, canvas pixels and also using the advisory overland attribute to pan the view...but none of these options seemed to be the best fit.  i might be able to use the advisories and the united states layer to get an intersection and then zoom to the interesection. this might also be needed to add the levee layer as needed. 
2. also spend time looking at the SLD and the different hindcast geotiffs. it seems there is a wide disparity between the no data values/etc. - which is causing issues when using the same SLD. 

**October 13, 2020**

1. Finished majority of hindcast toolbar and created pull request. Implmented changes to text and disabled zoom to functionality after adding hindcast layer according to Karen's requests. 
2. Cleaned up old branches/etc. 

**October 14, 2020**

1. Started updating the wind timing reports to the new report design.  Transitioned to new fields and renderors, etc. 

**October 15, 2020**

1. More wind time report work - added logic to get States for POI and worked on other issues with the POI object and showing/hiding the columns

**October 15, 2020**

1. Spent time working throught hindcast dimension issue with Michael.  Main issue is that we might have multiple hindcast products for 1 storm id.  Thus we need to use a different dimension such as hindcast_id in order to make each value unique and thus grab all the available granules from a Get Capabilities request from the dimension. 
2. Wind Report - added logic to get columns and text to show/hide. Added click event to fire off creation of another report, etc. 

**October 19, 2020**

1. Finished up reworking report design.  Added wind history report to the new design. 
2. Started investigating the logic behind the wind worker and trying to understand how it works and ways to make it more efficient and more clear. 

**October 20, 2020**

1. Submitted pull request for wind report redesign.  Spent some time figuring out if link in wind history report was necessary - it was not as the report would always come back null since the wind history counties have no present wind. 
2. Started adding changes to hindcast panel.  Added publish date to dropdown combobox, added export button, and msg box disclaimer.  Did some research around exporting geotiff from geoserver, etc. 

**October 21, 2020**

1. More changes to the hindcast panel.  Started adding to the export button and more research on different ways I could download the geotiffs. It seems the best solution is to just download directly from the source files that are stored on hvx-docs-1 server.

**October 22, 2020**

1. Worked on function in hindcastController that fetches and parses html from the hindcast surge directory.  Spent a lot of time figuring out how to parse the returned html text to get the file names.  These names are then looped through to select which layer to download/export. 

**October 23, 2020**

1. Created pull request for hindcastController - 
2. Added filter box to probabilistic wind timing report. 

**October 26, 2020**

1. Disabled operational and training buttons  - this was needed because MIT is refactoring the training scenarios. 

**October 28, 2020**

1. Did some more work to the hindcast view. Updated the text and centered buttons - added storm name to the legend, etc. 

