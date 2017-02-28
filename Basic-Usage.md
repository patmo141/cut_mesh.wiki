[Video Demo](https://youtu.be/T23udYnATgQ)

# Select a Mesh object in Object Mode
Notice that the object is highlighted in orange

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/selected_active_object.png)
# Run Polytrim from the Spacebar Menu
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/space_bar_menu.png)
# Leftclick to add cut points.

Left click on the model to add in nodes of the cut line.

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/draw_points.png)![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/draw_points_2.png)
# Left-click and drag to sketch a cut line
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/sketch.png)
# Left-click the last node to close the loop
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/toggle_cyclic.png)

# Slice/Trim/Carve  across a mesh
1.  The cut must start on a non manifold edge (green dot will appear with hover)
2.  The cut must end on anon manifold edge (green dot will appear with hover)
3.  Better to MOVE endpoints than delete them (it sometimes causes errors)
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/mesh_open_cut.gif)

# Cut within mesh surface (hole)
1.  The cut most start within the mesh (A slice can not be converted to a hole)
2.  The cut must be a closed loop (left click on last point)
3.  Once the loop is closed, it can not be "opened"
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/mesh_closed_cut.gif)

# Press 'C' to preview the cut (mandatory step)
1.  Press 'C,'  the cut will turn green, might turn red if some segments have failures
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/cut_preview.png)


# Press 'S' then 'Left-click' to place a seed point.
This defines which side of the cut line the following actions will affect.  The addon will also do some pre-calculation at this step so it may take a few seconds.
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/select_seed.gif)

# The final step offers several options for how the cut is completed.  These shortcuts attempt to match the default Blender keymaps for mesh operations.
* 'Shift + D' - Duplicates the region, leaving original mesh in tact
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/shift_d_duplicate.gif)

* 'X'   - Deletes the region, altering the original mesh and leaving a hole
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/delete_x.gif)

* 'P'   - Separates the region into a new obeject, leaving a hole in original mesh
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/p_separate.gif)

* 'Y'   - Splits the region, altering the mesh, but leaves it as part of the original object
* 'K' - Cuts the region, adding geometry into the original mesh, like the regular blender knife tool

