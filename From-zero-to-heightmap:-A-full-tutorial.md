>[!WARNING]
>As of the date of these tutorials, the Editor for Cities: Skylines II is not officially supported. Use the Editor at your own risk. These tutorials are provided to give map makers the knowledge to gather and process the data for heightmaps when the Editor is officially supported. This tutorial will not cover importing of heightmaps in-game until the Editor is officially support by Colossal Order.

Map data attribution: Map services and data available from U.S. Geological Survey, National Geospatial Program.

# Overview
This tutorial will walk through the process of creating the first iteration of a heightmap for Cities: Skylines II using QGIS 3.34.0-Prizen. By the end of this tutorial you will know how to:
- Add a geographic center point to your project that will be the center of your map in-game
- Create buffers for the total and playable map areas
- Download the minimum Digital Elevation Model (DEM) files needed for your map from USGS National Map download service
- Clip the DEM to sizes needed for the total and playable areas in-game
- Convert the DEM into a game-compliant file format
- Create an overlay using OpenStreetMaps (OSM), if you wish to make a 1:1 recreation

>[!IMPORTANT]
> I am not a QGIS expert, just a hobbyist who thought it would be helpful to provide a tutorial. If there are any steps in this process that could be improved upon, please let me know.

# Tutorial area of interest
This tutorial will use [Pittsburgh, Pennsylvania](https://en.wikipedia.org/wiki/Pittsburgh) as the area of interest, centered on the coordinates of the Allegheny Courthouse as provided by Wikipedia/GeoHack.

# Project setup
Create a new project in QGIS and save it to a directory of your choice. There will be a number of files created during this process, so I suggest a folder structure similar to:
```
pittsburgh
├───cs
└───qgis
    ├───gpkg
    ├───src
    └───tif
```
In order to keep the files organized.

From the Browser panel, expand the XYZ Tiles source, and double click OpenStreetMap to add an OSM layer to the project. This will be helpful in checking the center point we create in the next steps, and for generating an overlay later.

![add-osm](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/79dd588e-f3df-4359-8c22-13dfe3a0f67d)

# Add center point based on chosen coordinates
Our chosen coordinates are the coordinates provided by Wikipedia/[GeoHack](https://geohack.toolforge.org/geohack.php?pagename=Allegheny_County_Courthouse&params=40.4384_N_79.9961_W_region:US-PA_type:landmark) for the Allegheny County Courthouse in Pittsburgh:

| X | Y |
| --- | --- | 
| -79.9961 | 40.4384 |


Navigate to `Layer -> Create Layer -> New GeoPackage Layer...`

![new-gpkg-layer](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/271dca2c-7d4f-4940-9c99-e6945d744eda)

In the resulting New GeoPackage Layer dialog:
1. Click the three dots next to the Database field and choose where to save the file. I choose `center-geo.gpkg` as my naming convention to identify that this layer will be in a Geographic Coordinate Reference System (CRS)
2. Change the Geometry type field to Point
3. Change the dropdown underneath Geometry type to EPSG:4326 - WGS 84 (if it is not already)
4. Click OK
>[!IMPORTANT]
> Saving the each file to disk is an important part of the process. If you do not do this, QGIS will create temporary layers that will not be able to be used the next time the project is open.

>[!NOTE]
> Using EPSG:4326 for the geographic center point ensures that we can enter exact latitude and longitude coordinates for our center point. Later in the tutorial, we will convert this into a layer that allows the use of meters for measurement.

![geopkg-dialog](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/f8984008-67c8-4993-997d-b973938969c9)

There should now be a new layer in your project called center-geo, located in the Layers panel:

![center-geo-layer](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/0aceb180-e487-4e4d-8763-e09df5c2ec59)

With the center-geo layer selected, navigate to the [Toolbar](https://docs.qgis.org/3.28/en/docs/training_manual/basic_map/overview.html#ls-an-overview-of-the-interface):
- Click on Toggle Editing ![toggle-editing](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/eccb6f29-de9a-4129-88e0-2579d592a36a), which will allow us to edit the layer
- Click on Add Point Feature ![add-point-feature](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/fbb8f377-c745-4cb5-86ca-bbedfc78842f)
- Click anywhere in the Map Canvas (where OSM should be showing a world map) to add a point to the map, and enter 001 in the fid field in the pop-up that appears
- Click Vertex Tool ![image](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/13277335-2a97-4c42-9f5a-589a90a85f66) and right click on the point that was just created

This will open up the Vertex Editor in the lower left side of the QGIS application: 

![vertex-editor](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/b8102ee9-cf23-4cf9-9c4b-b3ffc73cd8d9)

- Paste in the coordinates for Pittsburgh referenced above
- Click Save Layer Edits ![save-all-edits](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/e06f4a00-d502-4bcc-a422-144f05d7596c)
- Click Toggle Editing again to turn off editing
- Zoom in on the map and click Zoom To Layer ![zoom-to-layer](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/b68d3834-093c-41d3-b8fa-0fdef5e4faa7) to center the Map Canvas on the center point

We now have a center point at the exact coordinates we want. In the next section of the tutorial, we will reproject the center and create buffers for the playable and total areas of the map. 

# Reproject center point to Projected Coordinate Reference System
>[!NOTE]
> This section is a little bit circular. In order to project the center point into the proper coordinate system, we need to know the projected CRS our project will ultimately use. To accomplish this we'll do an exploratory download and import of a single DEM tile to find the proper CRS.




 