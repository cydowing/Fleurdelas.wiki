##### fleurdelas::radiusSelection


This function select all the points that lie within the radius distance. Selection process is independante of the elevation. It considers the data set as flat.
 
```idl
result = lasObj.radiusSelection(center, radius [,indexPoints][,/CURRENT])
```

Result is an index array of the selected points. If no points are found Result have a !NULL value.


###### Available parameters

* center is a scalar value that represents the point index number to consider as the center of the circle selection.

* radius is the radius distance used for the selection. **Note that the unit need to match the coordinates units.**

* indexPoints is an optional array to define on which set of points the selection need to be done (related to the LAS file general index). If this is not set the selection will be on all the points contained in the LAS file.

###### Available keyword

* CURRENT if set, the selection will be on the actual points set hold in the data object.


<br/>
<br/>
***
##### fleurdelas::sphereSelection


This function select all the points that lie within a sphere distance.

```idl
fleurdelas::sphereSelection(center, radius [,indexPoints] [/CURRENT])
```

Result is an index array of the selected points. If no points are found Result have a !NULL value.


###### Available parameters

* center is a scalar value that represents the point index number to consider as the center of the circle selection.

* radius is the radius distance used for the selection. **Note that the unit need to match the coordinates units.**

* indexPoints is an optional array to define on which set of points the selection need to be done (related to the LAS file general index). If this is not set the selection will be on all the points contained in the LAS file.

###### Available keyword

* CURRENT if set, the selection will be on the actual points set hold in the data object.


<br/>
<br/>
***
##### fleurdelas::polygonSelection, boundPoints, indexPoints


This function select all the points that lie within a polygon. Selection is perform in top view mode.

```idl
fleurdelas::polygonSelection(boundPoints [,indexPoints])
```

Result is an index array of the selected points. If no points are found Result have a !NULL value.


###### Available parameters

* boundPoints is a scalar value that represents the point index number to consider as the center of the circle selection.

* radius is the radius dist
