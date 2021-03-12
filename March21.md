**March 2, 2021**

1. meeting with Karen, Patrick, and Adel to go over current work, etc. 
2. worked on the issue with polygons not drawing correctly over the international date line

**March 3, 2021**

1. continued work on the issue with polygons not drawing correctly over the international date line - finally came to the conclusion that the source data alredy had the 'stretching' built into the feature geometry and it was not actually an issue with open layers rendering. 

**March 4, 2021**

1. exported shpfile of basins for NHP
2. helped Nikhil with some core.properties issues. 
3. code review of the iwebmodules/webclient code merge. 

**March 5, 2021**

1. Troubleshooting issue with clip tool basemap layers and print/export breaking - this only seems to be happeining to me?  After much back and forth with Karen, myself, and Nikhil I went back and added className = ol-layer to the basemap layer.  

**March 12, 2021**

1. Updated sources for new self hosted QPF kml data.  Created new function that parses XML to get the correct timeStamp for the Legend Display. Still need to update opacity and clean up. 