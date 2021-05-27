**May 3, 2020**

1. updated the evac zones for NC

**May 4, 2020**

1. weekly meeting, etc. 
2. work on new tickets - resources tab, etc.

**May 5, 2020**

1. more work on new tickets - updating fema regions and removing 60 and 72 hour forecast from the wind ring GIS export

**May 6, 2020**

1. Pull requests for finished issues - fema regions, etc. 
2. Watched webinar for hurrevac

**May 7, 2020**

1. Make radio buttons/surge explorer window responsive to different window sizes

**May 10, 2020**

1. Finished responsive radio buttons and made pull request with all the changes. 

**May 11, 2020**

1. Cleaned up base location issue that popped up with change to fema regions. Submitted pull request, etc. 
2. Looked at issue with dates for ETA - need to change with Michael 

**May 12, 2020**

1. Reviewed Quick Layers code from Nathan
2. Started adding new River Flood Outlook layer to code - updating location, etc. 
3. When doing that code I noticed click events creating pop up windows - started investigating where this was happening. 

**May 13, 2021**

1. finished river flood outlook - pushed pull request
2. looked into date line storm track issue that was troubling nikhil
3. created issue and got Nikhil involved with pop up window layer click issue. 

**May 17, 2021**

1. researched issue with wsp not returning correctly on reports - seems that different database tables had different time stamp data types.   We ended up resetting the geoserver time setting to GMT and this seemed to solve the issue. 

**May 18, 2021**

1. meeting with the team - we went over the move of all the wsp data and hindcast data from gluster to efs, hindcast surge, etc. 
2. looked into the issue with select interactions - started filtering out layers that we did not want to be selectable - this could be done by adding an unmanaged layer to the map but this would have created some additional changed. 

**May 20, 2021**

1. Troubleshooting reports - WSP is in gluster on both DEV and PRD - TOA only on DEV - moving everything to EFS - permissions on .jars were different too. 
2. Trobleshooting issue with gage layer - switching it back to a map service seemed to help. 

**May 26, 2021**

1. Fixed issue with print not working with storm info box and updated some of the labels for the base location UI. 
2. monitored reports - everything was cut over from /gluster to /efs-geo - so far so good. 

**May 27, 2021**

1. More updates to the labels in the base location UI. 
2. Updated date in ETA hindcast. 
3. Started working on Storm Summary Button. 