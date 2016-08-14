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

# Press 'C' to preivew the cut (mandatory step)
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/cut_preview.png)

# Press 'S' then 'Left-click' to place a seed point
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/seed_placement.png)


# Press 'D' to calculate the cut on BMesh (mandatory step)
![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/press_D.png)

# The final step offers several options for how the cut is completed.  These shortcuts attempt to match the default Blender keymaps for mesh operations.
* 'K' - Cuts the region, adding geometry into the original mesh, like the regular blender knife tool
* 'Shift + D' - Duplicates the region, leaving original mesh in tact
* 'X'   - Deletes the region, altering the original mesh and leaving a hole
* 'P'   - Separates the region into a new obeject, leaving a hole in original mesh
* 'Y'   - Splits the region, altering the mesh, but leaves it as part of the original object

![](https://dl.dropboxusercontent.com/u/2586482/cut%20mesh%20documentation/final_result.png)
