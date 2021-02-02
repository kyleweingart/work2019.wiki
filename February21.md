**Feb 1, 2020**

1. Responded to GeoSolutions - sent them some sample data 
2. Tried to reproject the tiff that GeoSolutions said may have been causing problems (still no success)
3. Meeting with new team member Nikhil
4. Worked on the clip layers tool - almost done (need to clean up code and push to my dev environment for testing)

**Feb 1, 2020**
1. Back and forth with GeoSolutions and William Booth regarding the American Samoa surge geotiffs. Ultimately it was discovered that the datum being used by the geotiffs provided was not compatible with geoserver. We asked William to reproject the tifs into a suitable projection that is registered with geoserver. 
2. Worked on clip tool - figured out that i needed to add a class name to the basemap layer to stop it from getting clipped with orther tile layers. 