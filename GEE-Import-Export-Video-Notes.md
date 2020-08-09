### From this video 

https://www.youtube.com/watch?v=C_Yvg2XGZdI&feature=emb_title

ee.image

region(Geometry) : region of imge to export

dimensions(in pixels) : width and height of image

crs : Coordinate Reference System

maxPixels : prevent large exports; default is 1e8

Code Editor: Manage properties of an 'asset' (photo)

CAN MANUALLY ADD A DATE ON IMAGE

---> GUI and poss. Python

CAN CONFIRM GEOMETRY (TILE) IMPORT

-import as 'feature' option

var feats = ee.FeatureCollection(json.features); 

--will return a coordinates parameter in the list of "features" for each point

/* EXPORTING */

ALL BANDS MUST BE OF SAME PIXELTYPE

image.visualize --> method converts image to 8-bit RGB image for display/export

--->visualization params in docs as well

//obtaining native scale of RGB bands

`{img name}.projection().nominalScale().getInfo()`

Export.image.

Map.addLayer() = adding bands to location

`ee.ImageCollection.filterDate()`


// Assemble a collection of Landsat surface reflectance images for a given

// region and day-of-year range.

var lsCol = ee.ImageCollection('LANDSAT/LT05/C01/T1_SR')

  .filterBounds(ee.Geometry.Point(-122.9, 43.6))

  .filter(ee.Filter.dayOfYear(182, 243))

  // Add the observation year as a property to each image.

  .map(function(img) {

    return img.set('year', ee.Image(img).date().get('year'));

  });

// Define a function to mask out image clouds and shadows.

var cloudMask = function(img) {

  var qa = img.select('pixel_qa');

  var cloud = qa.bitwiseAnd(1 << 5).or(qa.bitwiseAnd(1 << 3));

  return img.updateMask(cloud.not());

};

// Define a list of unique observation years from the image collection.

var years = ee.List(lsCol.aggregate_array('year')).distinct().sort();

// Map over the list of years to build a list of annual image composites.

var lsCompList = years.map(function(year) {

  return lsCol

    // Filter image collection by year.

    .filterMetadata('year', 'equals', year)

    // Apply cloud mask.

    .map(cloudMask)

    // Reduce image collection by median.

    .reduce(ee.Reducer.median())

    // Set composite year as an image property.

    .set('year', year);

});

// Convert the image List to an ImageCollection.

var lsCompCol = ee.ImageCollection.fromImages(lsCompList);

## Defining hand–made tile
```ee.Geometry.Polygon(
  [[
    [-103.84153083119054, 49.083004219142886],
    [-103.84153083119054, 25.06838270664608],
    [-85.64817145619054, 25.06838270664608],
    [-85.64817145619054, 49.083004219142886]```