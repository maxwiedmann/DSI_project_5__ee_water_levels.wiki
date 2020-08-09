### Getting water levels: 
```
# Load an image.
image = ee.Image('LANDSAT/LC08/C01/T1_TOA/LC08_044034_20140318')
# Create an NDWI image, define visualization parameters and display.
ndwi = image.normalizedDifference(['B3', 'B5'])
# Mask the non-watery parts of the image, where NDWI < 0.4.
ndwiMasked = ndwi.updateMask(ndwi.gte(0.4))
ndwiId = ndwiMasked.getMapId({'min': 0.5, 'max': 1, 'palette': ['00FFFF', '0000FF']})
# Display the map with folium!
center=[38., -122.5]
Mapdisplay(center,{'NDWI masked':ndwiId})
```
### How to grab an image collection

```
collection = ee.ImageCollection('LANDSAT/LC08/C01/T1_TOA')\
.filter(ee.Filter.eq('WRS_PATH', 44))\
.filter(ee.Filter.eq('WRS_ROW', 34))\
.filterDate('2014-01-01', '2015-01-01')
```

### Highlighting a target area using opacity (or any layer property using a geometry)
[Example code](https://code.earthengine.google.com/67cf6f84b2712bde09a4b2815060db6c)
```
var targetArea = ee.Feature(ee.Geometry.Polygon( ...
);
var dataset = ee.ImageCollection( ... ) 
                  .filterDate( ... ) //some of these are superfluous, 
                  .filter( ... )     // just trying to be thorough with the "template"
                  .map( ... );

var tarVisParams = { ... };
var baseVisParams = { // Identical to tarVisParams EXCEPT add this line:
               opacity:0.3 
               }; // (opacity in [0,1], lower is fainter and <.5 is recommended)
Map.addLayer(dataset, baseVisParams , 'VisBase');
Map.addLayer(dataset.clip(targetArea), tarVisParams , 'VisTarget');

Map.centerObject(targetArea);
```