**April 1, 2019**

1. Sick Day

**April 2, 2019**

1. Got surge explorer to work with new geoTiff raster solution - layers now being added to the map - still need to refactor additional MIT built in functionality

2. Meeting with Boundless for new solution to the Open Layers that fixes the symbology blending issue. They created a color map and added functions to the operations to fix the issue. Still some artifacts being drawn on zoom. Incorporated new code into HVX in dev. 

**April 3, 2019**

1. Reviewed why artifacts are being drawn on zoom/pan with new surge explorer. Found that functions are running multiple times.  Boundless thinks we could use a timeout/debounce to avoid multiple runnings. 

2. Picked up integrating new Boundless surge explorer solution with old MIT solution.  Can now display/remove maps, etc.  Need to work on update button. 
