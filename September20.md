**September 1, 2020** 8 hours

1. Worked on getting the rabbit mq server to work with my dev environement with no luck. i'm still getting pop up error messages when interacting with the map. 
2. Worked on some new functionality for the Remove Closest Flag - updated style to be a big red X when removing a flag
3. Contacted Adel and tried to figure out why webpack was not picking up new file that i've created to try to add get forecast functionality. 

**September 2, 2020** 8 hours

1. After discussions with ADEL he showed me a way to get the popup error messages to stop - in webclient/node_modules/nhp-iweb-modules/core/src/main/js/iweb/core/Mediator.js comment out line #100 , and you don't have turn it back on since it wont get pushed back to the repo - then restart webpack 
2. Figured out how to get modules to show up and get controller listener events to work. you need to load it in main.js if you have a load function for registering event listeners and that kind of stuff. I guess you need restart webpack whenever you move a file as well. 
3. Worked on getting TOA time labels in sync with the users time zone - parsed KML to get timeZone attribute. 

**September 3, 2020** 8 hours

1. Worked on time zone labels - figured out how to get difference between userTime and toaTime zones and update the labels from toaTime to user Time based on the difference. 

**September 4, 2020** 8 hours

1. Finished TOA time zone labels - created function to take input and updated based on the offset between user system time zone and toa timezone.  Pushed changes to my dev site and created pull request. 

**September 8, 2020** 8 hours

1. Documented webpack issues i had with help from Adel.

**September 9, 2020** 8 hours

1. Reorg and creation of new ForecastModule and related View and Controller. 
2. Used surge viewer as a template to create - issues with the load mask

**September 10, 2020** 8 hours

1. worked on forecast module - got Error Messaging and Ext.XTemplate working and rendering images in the Forecast Window with the response forecast data from a fetch request
2. investigated why gage layers were not working properly - there were issues with NOAAs Server
3. reviewed Adels code for TWO viewer

**September 11, 2020** 8 hours

1. worked on getting the styling for the forecast cards into the ext template - updated CSS, sizes, etc. added additioinal html to the template

**September 14, 2020** 8 hours

1. more work with ext template - created functions within the template to create dymanic values, worked with Css layout to make sure everything looks good

**September 15, 2020** 8 hours

1. added click listener to each forecast card, added update hour to title , added hi and lo text, added point to map layer, etc. 

**September 16, 2020** 8 hours

1. added date to title, worked on new back click event button, etc on forecast viewer
2. issue with qfc precipitiation map services - emailed gis group, etc. 

**September 17, 2020** 8 hours

1. updated excessive rainfall legends and added stroke fill
2. forecast viewer - created function to handle hiding/showing elements, moved tpl to view, changed position of window on initial show 

**September 18, 2020** 8 hours

1. migrated inline css styles to css classes
2. added some dynamic css in js to handle dynamic padding etc. 
3. did some review of adels print function and label fix

**September 21, 2020** 8 hours

1. submitted forecast to Karen - she wanted the layout horizontal with some other changes so i worked on that for a lot of the day 
2. checked up on adels print function - still needs some checking. 

**September 22, 2020** 8 hours

1. reviewed adels print function - still some issues
2. submitted changes to Karen for horizontal layout
3. worked on getting ol style popup display to work with the extjs forecast window. made some progress but still some issues.  need to get the ext window and the popup window to seamlessly work together. there are some issues with elements not drawing correctly, etc. 

**September 23, 2020** 8 hours

1. Spent time getting forecast window to take up 80% of map and open without any cards split, etc. 
2. more testing with popup and extjs and open layers

**September 24, 2020** 8 hours

1. Continued trying to integrate ol with extjs in the forecast window. I had the idea to use css to add a triangle to the window div- which kind of worked but it is very hard to control where the div will be placed and therefore where to put the triangle.  Also it only seemed to work when i used position:fixed - otherwise the triangle was inside the window instad of outside
2. Also had the idea to use open layers symbol to create a triangle  using the style function where the user clicked. Once again this caused some other issues - 1. zindex was on map level so the window always draws on top and gives it a strange look. 2. where to put the window- resizing the window, window size all created issues. 
3. seems i need to completely get rid of the the extjs window component and instead use open layers exclusively to get this to work with no issues. 

**September 25, 2020** 8 hours

1. Started rewriting the forecast contoller to use template literals and open layer popups instead of extjs windows. Got pretty far but having small issue with click on forecast cards being registered as a click event on the map.  
2. Started looking at the new surge hindcasts products

**September 28, 2020** 8 hours

1. Continued working on new implementation of the forecast window using vanilla js and open layers.  Got the map click event to stop propogating and added button click event for forecast descripiton, etc. 

**September 29, 2020** 8 hours

1.  Continued working on new implementation of the forecast window. Did some debugging and added new css etc to push the tool into vanilla js and ol. added load mask,etc.

**September 30, 2020** 8 hours

1.  Continued working on new implementation of the forecast window.  updated load mask and some css - spent a lot of time figuring out why the back button was not deleting the previous forecast descriptions. Tried about a million ideas but finally got it working when moving the popup div to a let variable and recreating everytime the create forecast button was clicked. 

        To Do: toolbar button, add stuff IE, go thru exisiting code and refactor/simplify, window size depending on size of map container, etc. 

