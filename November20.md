**November 2, 2020**

1. Added param to the base map view to disable map rotation.  There had been reports of user accidentally rotating maps when using touch based devices when all they wanted to do was pinch zoom, etc. 
2. Started working on setting basemap as a user defined setting. 

**November 3, 2020**

1. Election Day - took a floating holiday

**November 4, 2020**

1. Worked on the user settings for basemap.  User can now change basemap in the user setting dialog combobox and the selected basemap will be shown and saved to the users profile- which means the user's preferred basemap will be the default when they login to HVX. 

**November 5, 2020**

1. Tested using fire events on the map module in iweb modules from webclient instead of doing a dom query selector to force a click event.  This worked and could be an option going forward but i stuck with the original logic as it was already working well. Submitted pull request. 

2. Meeting with Karen to go over the map extents and other matters, etc. 

3. Started working on adding user defined map extents to the map settings and the user profile. Similar logic to the the basemap - still some additional logic to work out and some design considerations for the view. 

**November 6, 2020**

1. Worked on the map extents.  Added more logic to comboboxes, etc.  Map extent can now be defined by the user.  Uses open layers to create a new view and add it to the map. The new view has the user defined extent.  There are still a few bugs/kinks to work out but we are well on the way. 

**November 9, 2020**

1. Fixed issue with console warning that was showing up when user first logged in to the new basemap setting. issue was due to the config object for an old user already being created. now if the config.basemap is null it will default to 'Light Color Canvas'

2. Worked out more with the user defined map extent. Added new buttons, changed around where in the view the dockedItems. 

**November 10, 2020**

1. played with different settings, css, etc to get the view the way I want 

**November 11, 2020**

1. added handler events to buttons, handling functions, etc.  Continued playing with look feel and UX of the new feature.

**November 16, 2020**

1. quick fix to change the help document 
2. more work on the map extent dialog - button behavior, and logic, along with where and when to save extent to user settings, etc. 

**November 17, 2020**

1. Worked on logic of buttons and user profile save in the extent dialog - got everything working as expected - an else return statement threw me off but i figured out the bug. also worked on styles = extjs loves to add all kinds of nested components that create issues

**November 18, 2020**

1. Finished with the styles - pushed everything up to my dev instance and had issues with the user profile getting saved, etc. 
2. Started working on debugging issues. 

**November 19, 2020**

1. Finished debugging the issues.  Was kind of painful because i had to push everything to the dev instance to test.  Ultimately the issues were due to the fact that i was adding to the extent object before it had been initialized.  Thus changing config.extent.name = data.value.extent.name to config.extent = {name: data.value.extent.name} did the trick. Pushed everything to my dev instance and it all seems to be working good. 

**November 20, 2020**

1. After pushing map extent changes Karen got back to me and i misinterpreted the requirements.  Thus i went back and started modifying what I had done to fit the actual requirements (which are easier than what I did). Namely I just needed to use the user defined map extent when the user uses the zoom to full map extent button rather than limiting their pan/zoom/etc. capabilities to within that extent. 

**November 23, 2020**

1. Double checked last weeks work with new map extent, built on my instance with iweb modules, submitted pull requests, looked at animation but decided it was not worth the trouble. 
2. Started working on bug with reports - get errors when there is no active tab.  Also issues with the loadMask...

**November 24, 2020**

1. Finished working on report bug and loading mask issues. Ultimately decided to remove the loadMask logic from the ReportsContoller and put it into the reports specific controller instead.  Cleaned up some linting, etc with the files. 

**November 25, 2020**

1. Implemented new recommendations to the map extent branch. Updated the text and the button control logic as per Karens suggestions. 

**November 30, 2020**

1. There was an issue with the reports bug I fixed.  In my dev instance there were issues with the report tab layout - all the records were getting pushed down and creating a big gap (i have no idea why - it looked fine in my local dev instance but appeared in the my aws dev instance). 
2. I reverted my map extent changes so they would no longer have the reports bug fix merge in them - this should be ready for review when Karen is ready. 
3. Spend afternoon fixing and debuggin the  reports.  Reverted back to the commit without the load mask fixes.  Pushed all the loadMask logic back to the  reports controller and added a loaded property to the view object to test if load mask should be added or not (load mask was getting added after the report had already been generated - thus it was never getting hidden properly)