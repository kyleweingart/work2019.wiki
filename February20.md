**Feb 3, 2020**

1. submitted pull request for wind timing flags - this fixed async issue and other changes that mitll Jonathan had recommended in his review. 
2. PSugeController- got rid of all refernces and or functions that had to do with the deleted psurge Button.  Also made the request for extent async and updates some of the logic to be smoother. 

**Feb 4, 2020**

1. updated HVX API to add new item Northeast in the basin layer dropdown. Also changed order of the basin list and updated locations.location with new shapefile
2. added all these NE1 updates to PRD 

**Feb 5, 2020**

1. we are now using webpack instead of grunt for local dev environment - take a look at the package.json for additional npm commands - npm test, etc. Should also be able to npm install new libraries and import them into projects easily as well. 

`cd /Users/kyleweingart/Documents/HVX/code/hvx/hvx-src-webclient/webclient`

`npm start`

2. Worked to make surge flags asynchronous. This is tricky because it was using a loop inside a loop and the ajax requests are getting mixed up among different flags, etc.  Need to use promises or functional programming to manage the error. Adel sent me some info - good learning exercise. 



