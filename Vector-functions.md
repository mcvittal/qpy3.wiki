This page contains a listing of all the vector functions currently supported in Qpy. 

## clip
A function to clip a polygon feature to the extent of another polygon feature.  
Source: `modules/vector_toolsetA.py`

### Example:

    import qpy
    qpy.clip("polygon_to_be_clipped.shp", "extent_polygon.shp", "output_polygon.shp")

![Graphical example of the clip function](https://raw.githubusercontent.com/wiki/mcvittal/qpy/images/clip_function.png)

## erase
A reverse of the clip function. Erases overlaying polygon features from an input polygon.  
Source: `modules/vector_toolsetA.py`

### Example:
    import qpy
    qpy.erase("erased.shp", "cutter.shp", "output_polygon.shp")

![Graphical example of the erase function](https://raw.githubusercontent.com/wiki/mcvittal/qpy/images/erase_function.png)

## intersect
Calculates the geometric intersection of two shapefiles. 

### Example:
    qpy.intersect("shape1.shp", "shape2.shp", "output_polygon.shp")

![Graphical example of the intersect function](https://raw.githubusercontent.com/wiki/mcvittal/qpy/images/intersect_function.png)

## merge
Merges two shapefiles together. Can be points, lines, or polygons.



