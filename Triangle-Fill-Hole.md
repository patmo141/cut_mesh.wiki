# Triangle Fill Hole(s)
##  Citation/Attribution
Based on the Advancing Front Mesh algorithm discussed in section 4 of this paper
Wei Zhao, Shuming Gao, Hongwei Lin.  "A robust hole-filling algorithm for triangular mesh" 2007
[Paper Full Text](http://www.cad.zju.edu.cn/home/hwlin/pdf_files/A-robust-hole-filling-algorithm-for-triangular-mesh.pdf)


##Basic Use
1.  Edit Mode on a mesh object
2.  Edge Select Mode
3.  Select Non Manifold or Manually Select Holes
4.  "Triangle Fill Holes"
5.  Select Parameters
6.  Inspect Results

##Resolution Modes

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