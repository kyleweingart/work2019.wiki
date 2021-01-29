**January 4** 

1. Continued working on QPE mosaic - using raster source to combine values from different image mosaic granules and render results on the fly on the clint side 
        - need to convert units to rainfall in inches
        - need to work on SLD - very important to map this correctly 
        - need to investigate when there is only 1 image source layer
        - ingest process? naming, etc. (combine rasters at this stage?)

**January 5** 

1. More work on QPE mosaic - research of more services in the conditions tab - wrote email outlining the work/research, etc. - river flood outlook etc. 

**January 6 and 7**

1. My birthday - continue on map services etc. 

**January 8**

1. returned to the clip tool i was working on - looked into where i stopped and what work i need to finish to complete the new tool

        For next week: 
        1. What Layers should be clippable?
        2. How to reset/restore layers if/when they have already been clipped?
        3. Clipping multiple layers at once with different boundaries?
        4. Using multiple boundaries at once - eg Florida and Georgia - Drop box needs to allow selection of multiple states/counties
        5. Counties as a boundary?
        6. Base location state/county as default boundary?
        7. Rebuild on weingart-dev - There were a few issues with this build previously - clipping did not work as expected
        8. Where should this button go?

**January 11**

1. worked on clip tool - got my iweb modules code conflicts fixed and rebuild everything on my dev instance
2. emailed Karen about the tool - what layers to include, etc. 

**January 12**

1. got feedback from Karen and Matthew Green regarding the clip tool - started implementing some changes for the first version of the tool. 
2. Mostly this was adding logic to enable/disable the button on the toolbar when specific layers are added and/or removed

**January 13**

1. Clip tool - reworked the filter layers function logic 
2. created an clipLayersList object of all the layers that can be clipped 
3. Continued working on logic for enabling the button, etc. 

**January 14**
1. Worked on debugging the clip tool - there was an issue with layernames getting added to combobox, etc due to undefined layers matching object.alias
2. updated the clip window - got rid of base location, enlarged comboboxes, etc. 
3. started thinking about best way to add USA as clip layer - should try to make this as dynmaic as possible in order to add additional countries, regions, etc. 

**January 15**
1. Started trying to get WFS request to return all states and renderer to clip entire USA.  I was able to do a WFS request to get all the state JSON data but there seems to be a bug/issue with the vector renderer when using more than one feature - the clip layer would not render 
2. I tested this using differnt WFS requests - found/published test continents layer and it worked when only 1 North America feature was selected. 
3. Tracked down a USA outline shapefile I had previously used that needs to be added to geoserver and used as the basis for a new overlay layer url

To Do monday: 
        shp2pgsql - import usa_outline.shp into postgres - EPSG:3857
        publish the layer and update code logic to use this new outline when usa is selected 
        debug extent issues???
        push these changes up
        
        version2
        add additional overlay layers/logic to clip tool - new dropdown where you select basin, state, country, continent, etc - then new dropdown pops up with all states, basins, regions, etc. 

**January 18**

1. Published new usa_outline layer in both dev and prd geoserver. 
2. wrote new code to grab unique url for the new layer
3. added United States to the dropdown list
4. Searched for new clip icon - scissors.svg
5. Started working on debugging some of the issues i've found

**January 19**
1. More debugging - what happens if you clip multiple layers to different overlay layers - what should the default behavior be?
2. Still issues with wind graphic not redrawing to full extent

**January 20**

1. Debug issue with graphical wind probs - after readding layer it was still only showing the clipped area.  Fixed the issue by adding a 'clipped' layer property and changing the logic based on the layer.clipped value. 
2. Still some debuggin issues. (adding removing layers when tool is open, etc)

**January 22**

1. more debuggin of issues - moved logic from layer select into the clip button - working on getting layers behavior to only allow 1 clipped layer at a time 
2. issues with different names across different controllers, comboboxes, etc. - this is creating some confusion

**January 25**

1. Dug into the confusion mentioned above - added some more logic - fixed some things but im still sometimes seeing issue where a layer gets added multiple times and/or does not get removed properly.  Also sometimes seeing and issue where multiple layers are getting clipped instead of just one layer. 

**January 26**

1. More debugging - realized the clip layer needs to be removed and reset if the corresponding layer is turned off and on in the table of contents. Started working on a function that will perform this task. 

**January 27**

1. debuggin - fixed issue with clearing the clip layer is its layer is turned off in the TOC. Started debugging some other issues, etc. 
2. Hindcast controller - export data - what is going on with this?

**January 28**

1. Researched why hindcast export was not working - wrote Karen an email to document what I thought was going on. Sent an email to William Booth with the hindcast dowload page. 
2. Built new version of the clip tool on my dev instance to share with Matthew Green. 
2. Started working on getting the new america somoa slosh data created and published - ran into some issues with getting the data store to connect to the data - need to create a ticket with GeoSolutions to get their input

**January 29**

1. Created ticket with geosolutions to figure out issue with image mosaic store not publishing. 
2. Updated dev and prd with new as1 moew table - also updated locations table and basins_clipped. 