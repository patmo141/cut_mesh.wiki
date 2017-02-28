[Video Demo](https://youtu.be/T23udYnATgQ)

# Select a Mesh object in Object Mode
Notice that the object is highlighted in orange

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/selected_active_object.png)
# Run Polytrim from the Spacebar Menu
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/space_bar_menu.png)
# Leftclick to add cut points.

Simply left click on the model to add in nodes of the cut line.

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/draw_points.png)![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/draw_points_2.png)
# Left-click and drag to sketch a cut line
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/sketch.png)
# Left-click the last node to close the loop
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/toggle_cyclic.png)

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/mesh_open_cut.gif)
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/mesh_closed_cut.gif)

# Press 'C' to preivew the cut (mandatory step)
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/cut_preview.png)

# Press 'S' then 'Left-click' to place a seed point.
This defines which side of the cut line the following actions will affect
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/select_seed.gif)


# The final step offers several options for how the cut is completed.  These shortcuts attempt to match the default Blender keymaps for mesh operations.
* 'K' - Cuts the region, adding geometry into the original mesh, like the regular blender knife tool
* 'Shift + D' - Duplicates the region, leaving original mesh in tact
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/shift_d_duplicate.gif)

* 'X'   - Deletes the region, altering the original mesh and leaving a hole
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/delete_x.gif)

* 'P'   - Separates the region into a new obeject, leaving a hole in original mesh
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/p_separate.gif)

* 'Y'   - Splits the region, altering the mesh, but leaves it as part of the original object


