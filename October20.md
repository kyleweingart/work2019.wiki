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