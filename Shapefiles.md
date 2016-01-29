
So if you look at the ["extrude"](https://github.com/SIFsatGSU/3DAtlanta/network) branch, it contains the shapefiles for the extrusions Emory gave GSU for the project.

**Note: You will have to open the documents in ArcScene.**

**[Labeled](https://github.com/SIFsatGSU/3DAtlanta/tree/extrude/Extrusions/Extrusions/Shapefile%20Labeled)** will show you the JPEG image of a 1928 map of Atlanta with the relevant buildings in the extrusion file on top of the map.

**[Ready to View](https://github.com/SIFsatGSU/3DAtlanta/tree/extrude/Extrusions/Extrusions/Shapefile%20Labeled)** shows the extruded shapefile of the entire city at the time. We are using these extrusions as the main starting point of the CityEngine workflow.


# Introduction to Shapefiles

#### Shapefile? The heck is that?!?!?!
***

No worries, it took us a while to learn too. Lets start top-down.

You are probably familiar with Google Maps, Bing Maps, or some other mapping platform right?

A **shapefile** is essentially a map that has a variety of data attached to it to give the map real spatial meaning. For the 3D project, a picture of a handwritten map made a long time ago was scanned for us to use. We put that picture into ArcGIS, a software in the Esri suite (One of the largest Geographical Information System vendors in the world).

In ArcGIS we can mark that picture with points, lines, boxes— whatever. And they'll all have some meaning in the real world with coordinates.

#### So? That ain't nothing special.
***
While that may not seem different than simply tracing a line and calling it a trail on a map, the shapefile format allows for researchers, data miners, and workers to all collborate together on one format and allow for data to transfer freely.

Using shapefiles can have drastic, dynamic impacts to maps from [mapping Nepal at the time of the 2015 earthquake](https://wiki.openstreetmap.org/wiki/2015_Nepal_earthquake) so that emergency crews knew where to host stations and shelters to [scrapping earthquake data](http://dougmccune.com/blog/2014/12/30/using-shp2stl-to-convert-maps-to-3d-models/) for study to see how they affect geological topology.

<script src="https://embed.github.com/view/geojson/dougmccune/3dmaps/blob/master/napa2014Epicenter/pgv.topojson"></script>


#### Cool, so what's the takeaway from this?
***
Well, if you're going to do heavy data work on maps, coordinate with others, and see how relationships between different variables affect the humans in these places, shapefiles can be a huge help to give an outlook of the data to make interpretations yourself.

### Where do I go to learn more?
***
There's a lot to GIS since it is a multifaceted study that can be in many disciplines like anthropology, archaeology, and others.

These are just some links I would recommend:

- [Wikipedia article on shapefile](https://en.wikipedia.org/wiki/Shapefile)
- [Penn State GEOG 482 course (really nice resource)](https://www.e-education.psu.edu/geog482spring2/c1.html)

If you're interested in some cool applications with shapefiles:

- [Doug Mccune's article on 3D printing maps](http://dougmccune.com/blog/2014/12/30/using-shp2stl-to-convert-maps-to-3d-models/)
- [CKAN data-store of the Nepal earthquake that showed realtime statistics](https://data.hdx.rwlabs.org/group/nepal-earthquake)
