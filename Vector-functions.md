This page contains a listing of all the vector functions currently supported in Qpy. 

## clip
A function to clip a polygon feature to the extent of another polygon feature.  
Source: `modules/vector_toolsetA.py`

### Example:

    import qpy
    qpy.clip("polygon_to_be_clipped.shp", "extent_polygon.shp", "output_polygon.shp")

![Graphical example of the clip function](https://raw.githubusercontent.com/wiki/mcvittal/qpy/images/clip_function.png)
