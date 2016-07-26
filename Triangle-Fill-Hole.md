## RESOLUTION MODES


Average - Collapses all new edges smaller than average edge lenght of hole boundary
        - Good for fairly regular/even edges

Min  - Collapses all new edges smaller than the smallest edge
     - Good for regular/even edges
     - Bad if there are very small edges, can cause crash or slow speeds
       Good to remove doubles on hole perimeter first to establish resolution


Min25 - Min + .5 * (Avg - Min)


Max  - Collapses all new edges smaller than the largest edge in the hole
     - Good for really dense meshes where  the hole filled does not need
       to have excessive detail

User -  Specify a minimum edge length
     -  Good when the others don't work