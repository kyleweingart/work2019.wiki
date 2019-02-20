**January 3, 2019**

1. Worked on finalizing the evacuation zone highlight on click event. There was a bug that created issues when 2 or more different evacuation zone layers were turned on.  It was possible to select one evac zone from each layer rather than just 1 total.  I fixed this bug by clearing all layers with title === 'overlay' when you click the mouse.  
2. Researched Ext.js - I'm trying to figure out the best way to add dynamic html elements on the fly.  It seems i could use the Ext Dom Helper or use Ext Components.  I'm researching the options and in the process looking for good ExtJS tutorials/books as I'm starting to realize I really need to get a better handle on the Ext.js framework going forward. 

**January 4, 2019**

1. Set up this work journal repo and wiki - locally stored under /Documents/2019. 
2. Researched how the popup window for the storm track works.  Discovered that the code for this is located in the advisoryDetailRenderer.js in the StormTrack folder.  Also the storm controller calls the renderer on line 2281.  
3. Used vanilla javascript to add evaczone popup div element to the DOM and populate id and class.  Popup currently has clicked coordinates as text and is a work in progress. Initially the popup was not setting the position where the click was happening (it was loading on outer edge of parent element) but after moving the appendChild logic from the click event to the loading section it worked. 

**January 7, 2019**

1. Finished adding the evaczone label popup using vanilla JS (it might be a good learning exercise to refactor this code using the ExtJS when time allows).  This required looking at evac zone data layer for each state/county and pulling the evac zone data.  Due to the different data models used by each county the location of the data was always slightly different.  It might be worthwhile in the future to create a comprehensive evac zone data model that all states/county are encouraged to implement to decrease the amount of code overhead.  Also, while doing QC the states LA, MD, MS, NH, and New Jersey have some specific issues that may need some database edits or additional attention.  

**January 8, 2019**

1. Fixed the evac zone label popup logic for LA(see above).  Attempted a few different fixes but settled on one that uses:
    > `else if (features[0].id_.substring(0, 2) === 'la') {
                  if (features[0].id_.substring(3, 12) === 'phase_iii') {
                    evaczone = 'Phase III';
                  } else if (features[0].id_.substring(3, 11) === 'phase_ii') {
                    evaczone = 'Phase II';
                  } else if (features[0].id_.substring(3, 10) === 'phase_i') {
                    evaczone = 'Phase I';
                  } `
 
   to create the approriate label text. Going forward it might be necessary to update the data model with an evac zone field and pull the text directly from that. This could be done to the shapefile before running the evac zone scripts (recommended) or added as an additional step in the scripts themselves.  
2. Created pull request to implement changes into master.  Deleted some leftover branches I forgot to delete before Christmas vacation. 
3. Created new branch to test if changing arrow functions back to es5 functions will fix IE browser issues with the ArrivalTimeGraphic tool.  Researched how to install IE on MacOSx to test the code.  Seems like running a windows VM might be necessary. 

**January 9, 2019**

1. Changed order of buttons on Toolbar.js and added to yesterdays pull request along with arrow function changes.  Seems these changes helped application load properly in IE 11.  
2. Started researching best way to add county labels/USACE Districts/states inclueding PR, etc to HVX in the resources tab. 
3. Found several services from TIGER and USGS that can potentially be used directly in HVX to label counties and draw states.  Started working with these services locally (OpenLayers examples) to test them out and see what best solution might be. 
 
**January 10, 2019**

1. Worked with the USGS county and state WFS service.  Got service to load locally - working on style function to control display and text labels at different resolutions.  Trying to work out the best method for only displaying one label for each county when it is a multipolygon.  Found several examples using a geometry function in stack overflow.  Labels are displaying but very crowded on the coast in areas with lots of coastal islands, etc. 

**January 11, 2019**

1. Was successful in getting 1 label to display for multipolygon counties using the geometry function with a few small tweaks.  This is all documented in the (OpenLayers examples) project. 
2. Started working with the Tiger ArcGIS Rest MapServices.  Working on getting the county layer and county label layer to get added to the default map.  Looking at the ESRI API and Open Layers but have not yet figured it out.  Need to search the web for more examples. 

**January 14, 2019**

1. Figured out how to get the county and county label layer to display using the 'Layers':'show:84,87,89' parameter option with the ArcGIS Rest Map Service.  Tested the performance of the Image vs Tile options. 
2. Added State / County Layer to Resources tab in HVX and integrated code to add / remove layer. 
3. Moved USACE district data into PostGIS using shp2pgsql and reprojected and registered with Geoserver in Sitevision and AWS. 

**January 15, 2019**
1. Added USACE layer to HVX with open layers
2. Spent the majority of the day working on the labelling SLD for the USACE layer.  SLDs are a bit complex but there is a lot of interesting things you can do with labels using functions, etc. that i was not aware of before.  Working on having a few different label rules for different resolutions to optimize the look. 


**January 16, 2019**
1. Updated HVX toolbar buttons - tooltips, images, etc. 
2. Figured out how to add ImageWMS from Geoserver with no errors - this corrected a lot of the issues i was having with multiple labels and made creating different text label rules for different resolutions in the SLD unnecessary.
3. Added USACE contact list to the Resources tab.  Moved the list to AWS server using SCP. I documented how I did it in the HowtoGuides. 
4. Started creating a group layer in Geoserver for states and counties.  Performance of the current service (Tiger) is drawing too slow and I'd also like some more bespoke cartography. 

**January 17, 2019**
1. Finished creating the layer group for states and counties in Geoserver.  Ended up creating a style group in order to do this. It took me a while to figure out the optimal scales for each layer using the <MaxScaleDenominator> SLD tag.  After quite a bit of trial and error I settled on the best scales for each layer.  I then pushed all the changes up to the AWS instance of Geoserver. 
2. Cleaned up my desktop - moved bookmarks around, saved websites I've been referencing a lot in the last few weeks, etc. 

**January 18, 2019**
1. Created layer in HVX reprensenting different forecast regions using Open Layers to draw lines.  Goal is to improve the basemap and render these regions on the client side instead of their current geoserver config.  I spent a bit of time struggling with the International Date Line but after transforming the lat long coordinates into Web Mercator everything ended up working well. Next week need to tackle labels for these new line features. 

**January 21, 2019**
1. Refactored line features to be an array of objects to minimize the amount of code and make things more elegent.  After working with the line text style in order to label the lines I could not easily figure out how to move the label to the top of the line.  There were possibilities to get the first coordinate of the line and potentially use that to label the text, but I decided to create a new label point layer which will give me more control over exactly where the labels are placed. Spent last part of the day styling the labels and moving them around to find best placement. 

**January 22, 2019**
1. Figured out how to get the first coordinate and last coordinate of the line and use that coordinate for input on where to place the text - necessary to add a geometry attribute to the style function in order to do this.  Spent majority of the day making the labels dynamic so that when you pan around the screen and zoom the labels are still visible. In order to do this I had to get the top view extent and compare it with the top line coordinate.  If the extent was greater than the line coordinate you create the style geometry with the line coordinate x.  If less you create the geometry with the extent coordinate x.  

    >`webclient/modules/datatree/src/main/js/hvx/modules/datatree/ToolsController.js`

**January 23, 2019**
1. Spent the day putting the finishing touched on the new forecast regions.  Pushed all code changes from my local project into the HVX project.  Fixed the issue with the overlapping labels by creating a getText function that uses resolution to determine which labels show at which resolutions and adding an additional line feature. Also figured out how to dynamically make the labels on the bottom of the region lines disappear at different places at different resolutions using an equation.  

**January 24, 2019**

1. Spent time looking at the ol.graticule.  Found ways to add different labels, etc. on the google but it seems a lot of the API is missing documentation.  There is still an issue with getting the graticule to wrap/repeat over the entire map.  Due to these issues I decided to cook up my own graticule layer using ol.layer.vector and style functions.  A lot of this work will be somewhat similar to what I've been doing with the forecast regions.  

**January 25, 2019**
1. Spent time working on my graticule layer.  Added different resolutions and labels. Refactored all the code to use a style array that is declared outside the stylefunction.  Working on getting the latitude labels to work correctly- there is an issue when crossing over the international date line. 
2. Had a meeting with Boundless to discuss the storm surge explorer.  It seems there approach will be to mosaic all the GeoTiffs together for each basin according to the parameters - then doing overlays with all these different geotiffs. 

**January 28, 2019**
1. Finished the graticule layer.  Migrated all the code to the HVX instance.  Labels worked in HVX but there is a small bug with the stroke when zoomed in to large scale 1 degree -  stroke changes from dotted lines to full lines.  
2. Added new ArcGIS Rest Services to the Mom Explorer.  New SLOSH MOM services for Hawaii, PR, and Hispaniola. 

    >`webclient/modules/sloshexplorer/src/main/js/hvx/modules/sloshexplorer/MomExplrController.js`

**January 29, 2019**
1. QC work for new Slosh mom services.  Created pull request to push changes to prd. 
2. Researched GISP certification and what it requires.  Seems there is a test required and a review of your professional work.  Next test is offered June 2019. 
3. Started doing an EXT js tutorial but it did not really help much.  I'd like to restart the Learning ExtJS book. 
4. Reviewed a few chapters in the GeoServer Guide.  

**January 30, 2019**

1. Reviewed GeoServer Guide.  Ch 4-7. Adding Data. Accessing Layers. Styling. Creating Simple Maps. 
2. Looked at Surge Explorer code.  Trying to understand logic for user parameters and requestin g WMS for MEOW. 

**January 31, 2019**

1. Reviewed GeoServer Ch 8 Performance and Caching. 
2. Reviewed and tested the gdal_warp and/or gdal_merge (differenece is that merge only uses nearest neighbor to resample while warp gives a bunch more options) tool in QGIS and command line to create a stacked imageMosaic. Using the separate parameter creates unique bands in the final stacked image mosaic.  These bands are named 1, 2, 3, etc by default but the names can be changed in the aux.xml file using the `<Description>NAME</Description>` tag.  Also created an imageMosaic store in Geoserver and added my mosaiced Tiff datasets.  

