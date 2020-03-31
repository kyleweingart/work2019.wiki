**March 2, 2020**

1. Worked on evac zones and basin layers. I'm making this layer async with promises and also 
refactoring the logic for when the popup overlay appears. I've broken down some of the code into reusable functions, etc to make it all easier to read and control the flow. 

**March 3, 2020**

1. Continued working on the evac zones and basin layers. The primary issue i've run into is how to iterate over an array of promises.  I've spend quite a bit of time researching and trying different things - but I think the answer is somewhere in the post I found. 

https://stackoverflow.com/questions/36094865/how-to-do-promise-all-for-array-of-array-of-promises

**March 4, 2020**

1. once again worked on the evaczone popup click event promises. The main issue was the multidimensional array that was returned initially with the promise all. Due to my naiveity i assumed i could grab the promise value easily - however that was not so because the value was actually buried within a multidimensional array.  Anyways after some trial and error i figured out a solution that works.  This work is all in the toolscontroller under the data tree folder. I used promises and then statements to control the timing of different events - now the click popup for the slosh basins only comes on if no underlying evac zones have also been clicked. 

**March 5, 2020**

1. cleaned up the tools controller work - reformatted, added comments, etc. then created pull requests and build on my dev server. 
2. deleted the autoSelectFromForecast buttton on the MeowExplorer - this functionality needs to be disabled for now as the logic to get the forecast into the config is updated. 
3. started watching some net ninja tutorials. 

**March 6, 2020**

1. did some ninja tutorials on aysnc and promises. 
2. was inspired and spent some time reworking my promise work on the evac zone layers from earlier in the week. now have array filters and maps instead of forEach, etc. 
3. created pull request for autoslect button. closed issues, etc. 

**March 9, 2020**

1. finished with the promise work i had started the previously friday with the evac zone layers. 
got the evac layer defined to a global variable in the ajax request so it works. 
2. started working on new multiple location wind timing report - did some investigating on the current report- modified the view, and came up with a plan of action

**March 10, 2020**

1. Kickoff meeting with GeoSolutions to go over our new contract - overview of our systems, what we use, what work is urgent. etc. 
2. Export GeoTiff Button - attempted to get this working in dev with intermittent results. Sometimes the app behaves as expected but other times it is returning 500 errrors.  Need to dig into the server logs and figure out why there are issues. 

**March 11, 2020**

1. working on multiple location timing report - isolated the pois and starting to get some WFS results - still need to add more logic to results, new functions, etc. 

**March 12, 2020**

1. multiple location timing report - updated the data store fields, etc. - I now have the POI data getting created and showing up in the report.  I modified the logic in the TOA report to create the poi objects that are then loaded into the store. Played with the promise logic to modify the flow - got rid of some extraneous data that is no longer needed. 

**March 13, 2020**

1. updated ne1_meow_inundation in both dev and prd
2. worked on poi wind timing report layout, etc. 

**March 16, 2020**

1. worked on the wind timing report - updated the layout - added titles, colors, font width and other styles to each row element.  Also added event listener on click event which will be used to create a sorter function...etc. Still need to get state, title, etc and make the requests for counties as well as finish the overall report look and feel. 

**March 17, 2020** (coronavirus work from home day 1 - 8 hrs worked.)

1. wind timing report - started the day continuing what i had done the day before - working with the event listener to sort when certain cell is clicked, working with the renderer i had used the day before...but then i discovered something - 

I can give each element in a view its own css class using the cls param. This allowed me to control the color of the header, font size, etc - this allowed me use to show the headers and get rid of the previous header rows that i had been using - this also allowed for all the built in functionality extjs headers already have - sorting, etc.  

Next i figured out how to use grouped headers - this allowed me to group all the headers into their storm categories, etc. 

**March 18, 2020** (coronavirus work from home day 2 - 8-9 hrs worked.)

1. wind timing report - continued adding to css and adding new features - title height, column properties, etc. - noticed that the bottom gits hidden when you expand the window
2. started working on getting state data into the report - spend a bit of time working with turf.js and getting used to it with a little success but still having issues. 

**March 19, 2020** (coronavirus work from home day 3 - 5 hrs worked.)

1. Got turf.js to return state data when intersection with point using the within function. Reports now include state for POI. There is still a problem when the poi is not within a state - currently it returns nothing - need to handle this better. 
2. Issues with the css seem different on weingart-dev site. I need to make some changes and rebuild and see what the issues are. 

**March 20, 2020** (coronavirus work from home day 4 - 2 hrs worked.)

1. fixed issue with obj returning no data for poi county data
2. started working on getting county WPS request to work

**March 21, 2020** (coronavirus work from home day 4 - 5 hrs worked.)

1. created county_4326 table with new attributes, etc. in dev 
2. published the new layer
3. started getting working WPS request results - although performance seems to be slow

**March 23, 2020** (coronavirus work from home day 9.5 hrs worked.)

1. worked on getting the county reports to populate 
2. spend a lot of time aggregating and merging objects from reponses to get data in a format for processing
3. issues with the requests for TS and STS data at the same time

**March 24, 2020** (coronavirus work from home day 8 hrs worked.)

1. more work on wind timing reports - bringing poi and county together, etc. 
2. meeting to go over evac timing reports with Karen and Nathan 
3. refactoring some code for better efficiency and readabiltiy.

**March 25, 2020** (coronavirus work from home day 8 hrs worked.)

1. managed to get the POI records and County records together and merged after promises have been returned. 
2. cleaned up some code, etc. - loading mask, etc. 
3. working with includes to filter out already existing county data and remove poi from stores when the includes in updated. 

**March 26, 2020** (coronavirus work from home 8 hrs worked.) 

1. finished working with includes to get includes and scope to work together. Created an array to hold all retrieved records for poi and county - that way they are cached and available to add and remove from the store easily without having to do the labor intensive geoserver ajax request again 
2. started organizing data and testing bugs, etc. 

**March 30, 2020** (8.5 hrs worked)

1. added some more logic to the if then statements for the includes - logic is using the store and the index to determine whether or not to make a new data request or load the data from the store. 
2. renamed wind timing report and brought back in the old report as per Karen's request. 
3. fixed the css so that the wind report new looks better in my weingart-dev

**March 31, 2020** (8.5 hrs worked)

1. meeting with Patrick - went over the failing WPS requests in the wind timing report - he sent out an email outlining some of the potential issues, etc that the logs are showing. 
2. cleaned up the code - got rid of a lot of the old commented out code, etc. 
3. reworked a few of the functions so i could hopefully have a better chance of getting successful responses and be able to test and debug some of the code