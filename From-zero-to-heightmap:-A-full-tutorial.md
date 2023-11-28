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
This tutorial will use [Pittsburgh, Pennsylvania](https://en.wikipedia.org/wiki/Pittsburgh) as the area of interest, centered on the coordinates provided by the Wikipedia page.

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
Navigate to `Layer -> Create Layer -> New GeoPackage Layer...`

![new-gpkg-layer](https://github.com/shankscs2/cs2-qgis-tutorials/assets/152224802/271dca2c-7d4f-4940-9c99-e6945d744eda)


 