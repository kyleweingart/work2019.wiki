**April 1, 2020** 7.5 hours worked

1. continued working on the wind timing report.  I have a list of bugs and or fixes i'm attempting to work through.  Today I fixed the updatetoptext function to work on the correct active tab and add the correct selected include items.  I then fixed an issue where the active tab was not getting its data removed and or added correctly - the other tab was getting added etc. 

**April 2, 2020** 9 hours worked

1. more work on wind timing - went thru some bugs and fixed them. - error handling on failed request, error when you grabbed reports before having an active advisory, update button disable and enable, etc. 
2. spent a bit of time trying to figure out how to add a unique store instance for each view - eventually scrapped this as i was using an array created in the controller to create a cache for already requested data and started adding a advId field, etc and filtering through these instead.  Just had a thought - might be able to push the empty cache arrays to the view - and populate each cache in the view array? 

**April 3, 2020** 7 hours worked

1. wind timing - spent majority of the day refactoring the calculate button to use store filter methods rather than the empty arrays - still have some debugging and refactoring to do but i think this is going to be a better method using out of the box extjs tools - new issue with having different stores get loaded up with the wrong data - i do need to exert some control over what data gets stored where and make sure the advisory's match. 

2. One thought i just had was that i can potentially check if the active tab id and the advisory id match up when you hit the update button - if they do not - clear the store and rerun the entire load.  
3. Another idea is that the onCalculateClick event can have a bit more complexity - i should pass parameters, etc with this to get the active tab, adv id, etc.

**April 6, 2020** 8 hours worked

1. refactored and solved issue with different stores getting populated with the wrong data when the working advisory does not match the active tab. I now grab the advisory object when the view is initialized and then use the advisory object in the view to call wps requests , etc. 
2. cleaned up code - got rid of some repeted logic, etc. 

**April 7, 2020** 7 hours worked

1. completed the first iteration of the wind timing arrival report - cleaned up all the code and created new comments, etc. - also updated the view renderer for certain columns and updated the code to display no data when data was not available
2. started looking into why some WPS requests do not work - i'd like to create a report with examples, etc. 
3. emailed Karen, etc. 

**April 8, 2020** 7.5 hours worked

1. updated wind timing report based on Karens requests - title name, description, etc. 
2. started investigating why WPS request for WSP probs is not working in dev. created new data 
in my local geoserver and started experimenting with my local client side code implementation for the county wps layers that i had done previously. 
3. meeting with Karen and Nathan - action item - write a new requirements document that outlines everything we need. 
4. started looking into some gdal map algebra/bilinear interpolation methods. 

**April 9, 2020** 8 hours worked

1. created WPS requirements report in GitHub to document list of current issues we are having with the WPS as well as a starting point for future requirments
2. did some research on why wind prb graphic was not showing up properly in dev env - seems like someone changed the cql filter and database table structure in dev env causing the issue
3. more research on WPS WSP not working - need to add results to issues tab

**April 13, 2020** 7 hours worked

1. reviewed some js fundamentals from my university of richmond bootcamp course. started the vanilla js 30 lessons in 30 days again- good way to get my head back into things. 
2. reviewed responses to our WPS issues from geosolutions - added links to documentation, etc. 
    - idea about only grabbing the 120 hr message from the grib2 data (what message is that?)
    - is there any reason to have dimensions in the TOA_TOD data - those gribs only return 4 messages for 1 time - why dont we just store each advisory as a custom dimension? 
3. created method to grab 120 hour cumulative values from the wind probs in my local js repo

**April 14, 2020** 10 hours worked

1. reviewed some WPS ideas/etc from my geoserver books - followed along but has some issues using the subprocess in the demo builder, etc. 
2. worked on getting filters to work so only certain counties and or states get returned as part of the request. 
3. worked more on WPS requests - went throgh advanced geoserver book and started playing with WPS Process Chaining using the Reference 

**April 15, 2020** 7 hours worked

1. brainstormed a few js projects i can work on to add some bells and whistles to HVX.  First I'd like to clip wind probs according to the continental united states.  also i'd like to add a slider to the meow explorer to show high to low surge. 
2. Reviewed different ways to clip a WFS layer by another layer(states). best options seem to be open layers/ext-ol/WPS. So far i've created a new project in my open layers sandbox and have been trying to get the clip to work with OL.  Next I'd like to create a WPS that return the data clipped. also might be able to use the open layer extension to create a mask/crop. 
3. I spent some time using npm to set up OL6 using modules, etc.  - ended up following the instructions found on the open layers site, etc. 

**April 16, 2020** 7.5 hours worked

1. Got layer clipping to work using open layers - clips different layers including the base map , rainfall etc according to the clip layer.  I would like to extend this and try to work with WPS and the ol extension library as well - would also like to do some more prototype work to get this up and running with buttons and layers to turn on and off, etc. 
2. Started playing with the WPS process building chains again - i'm having a hard time getting the example from the book to work properly (difference) - although i was able to run them all separately to get the results. Need to work on other examples, etc. 

**April 17, 2020** 4 hours worked

1. worked on more WPS processes - got several to work however i'm still having issues with clip. I'd like to find some additional examples of working WPS processes.  They seem to work pretty well when isolated but when trying to chain i'm having some issues. 

**April 21, 2020** 8 hours worked

1. Meeting with geosolutions to go over WPS and our general geoserver config.  We went over the itemized list of issues i created last week and discussed each. Some of the action items that we need to do to lay the groundwork are 1. install vanilla geoserver, 2. response format 3. data pipeline changes - should we be storing the data in image mosaics?

2. Worked with patrick to get some stack trace logs of non working WPS process for the wind probs in dev geoserver - bad gateway 504. 

3. Worked with Nathan to finalize ideal data return format 

4. Started looking into current dimension for our cumulative wind speed data - 
WMS Get Capabilites Request: 

`localhost:8080/geoserver/cite/wms?service=WMS&version=1.1.0&request=GetMap&layers=cite%3ADorian_cumulative_prblty_adv35_17p&TIME=2019-09-07T00:00:00.000Z&bbox=-180.25%2C0.75%2C180.25%2C60.25&width=768&height=330&srs=EPSG%3A4326&format=application/openlayers`

**April 22, 2020** 8.5 hours worked

1. worked on getting WPS clip request to work - was able to eventually get it to work with the usa state boundary - but i keep getting ordinate index errors when i try to filter out a county - all these projects are in my open layers prototyping project

2. added click event listeners to my vector clip project - started looking into using WFS spatial filters to only return data within boundary - need to look into this and WPS some more to get a better handle on working with inside and outside of open layers.

**April 23, 2020** 8.5 hours worked

1. worked with open layers and wfs filter requests - i have quite a few working examples in the open layers Filter project.  
2. One request that proved difficult was using viewparams and a open layers filter together - i always got empty results when trying to include the view params from windprobs

**April 24, 2020** 8 hours worked

1. meeting about Grib2 and WPS - i need to create specs for the TOA and wind probs data and maybe try to create my own mosaics locally
2. worked on my open layers WPS clipping - got it to halfway work - still not sure how to take existing WFS results and feed it into the WPS process without getting errors/issues

**April 27, 2020** 8.5 hours worked

1. Geoserver Configuration of Grib2 data write up - investigating current TOA/TOD and WSP data pipeline and how its published in geoserver along with thinking about new ways to use custom dimensions within a flat file

**April 28, 2020** 8.5 hours worked

1. meeting with GeoSolutions regarding migration to vanilla geoserver and grib2 image mosaic geoserver config
2. spent a lot of the day attempting to create a grib2 image mosaic in geoserver - not exactly sure how to create the indexer.xml file and other config files - need some straight forward examples 

**April 29, 2020** 8.5 hours worked

1. follow up with GeoSolution regarding creating the indexer.xml for the image mosaic Grib2 config - wrote up a ticket in the portal outlining that we need some assistance
2. worked on WPS clip and cleaned up all the work i've been doing over the last few weeks. i think i'm ready to start implementing some of the code into HVX

**April 29, 2020** 8.5 hours worked

1. started trying to implement the open layers layer clip functionality into a button in iweb modules that is located in the main toolbar. 
2. had some trouble linking the iweb modules to the new webpack dev server.  Spent quite a few hours trying to link the two. i created a document in the how to's outlining what i did. There is also a chat history in slack with adel. 
3. created new clip layer button and a new event attached to it. need to do some work deciding layout/functionality of the new button and how i want it all to work. existing code is very confusing/disorganized at the moment.  