## Raster vs Vector
Source: [http://adventurer.org.nz/](http://adventurer.org.nz/?page=gis/QGIS_tutorials/000_Introduction/050_Raster_vs_vector.txt)

There are two basic forms of geographic data: vector and raster.

|Vector Data|Raster Data|
|-----------|-----------|
|![](http://f.cl.ly/items/0e190A3e472R2E2a3H28/vector.png) | ![](http://f.cl.ly/items/461z2w0C32303n471O1b/raster.png) |
|Vector data are mathematically described points, lines and polygons. | A raster dataset is a grid of pixels, each containing a numerical value. |

Each has its uses. Vector datasets can model the location of individual objects, and have fields of attributes associated with them. Raster datasets can model continuous surfaces such as elevation or temperature, or can record themes like ground cover, or population density.

### Vector data

---

#### Geometry
Vector data has geometry. That is, all vector data take the form of points, lines and polygons.

A point is described either in cartesian coordinates of _x_ and _y_ values on a given projection and grid system, or as latitude and longitude.

![](http://f.cl.ly/items/1P0F302p411B2d441O14/cartesion_vector.png)

In a sense, all vector data are a collection of points arranged together. A line is described as at least two points -- start and end. A polygon is a line which has the start and end in the same place.

The geometry of a vector object may be simple or complex. A line object may comprise more than one line (in which case it would be called a multiline). A polygon object may be a cluster of objects, such as an archepelego of islands, or it may be a polygon with a hole in it, like a lake with an island in it.

All of these shapes are described by an object's geometry. Geometry itself is stored in the shapefile or database table in a variety of ways.

#### Attributes

The other component to vector data are attributes. These will be familiar to people who work with databases -- they are columns containing values describing certain things about the object the data are describing. A road, for example may be represented as a linestring mapping the centre of the road. It might have a name, and perhaps a grade -- something to distinguish a highway from a city street from a country road. We might also like to record it's surface -- whether paved, metalled or unsealed.

Each one of these attributes can be stored in a vector dataset. Each object in the roads table or file would contain values for its name, grade and surface. Roads can be displayed differently on the map depending on the values in some of these fields. A highway should be painted with a fatter line than a streed or a country road, and metalled surfaces could be shown as dashed, rather than solid lines.

### Raster data
---

Raster data are pakaged as a lattice, or grid, or array of numerical values. Each value is called a pixel, and it represents an area on the ground in geographic space.

The most commonly understood raster dataset is an aerial photograph. In this case, each pixel contains a value between 0 and 255 describing the intensity of light reflected from the location under the pixel into the collecting lens of the camera.

Colour photographs are comprised of three layers, one each for red, green and blue wavelengths.

Another common and very useful raster dataset is the digital elevation model or DEM. Each cell of a DEM contains a value not for intensity of light, but for elevation. DEMs are very useful, because you can use them to derive a lot of other great datasets, from hillshades to make topography stand out, to drainage and watershed boundaries, to predicting what can be seen from a given vantage point.

Rasters can also be generated to model other continuous surfaces, such as temperature, or ground cover (one value for forest, another for plantation, another for cropping etc), or animal population.

There are tools available from within QGIS to help you generate a hillshade from a DEM, or reference an aerial photograph to its location on the ground, or to perform calculations on the numerical values in any raster dataset.

#### Raster resolution
Just as a photograph can be said to have a resolution -- being the number of pixels per unit of length, commonly given ad dots per inch or DPI --a raster dataset also has resolution. In this case, it can have spatial resolution, radiometric resolution and in some cases temporal resolution.

The spatial resolution of a raster dataset is the area on the ground covered by a single pixel. This is easily measured in QGIS by zooming the image until individual pixels are visible, and using the measure tool to determine the width in metres of a pixel.