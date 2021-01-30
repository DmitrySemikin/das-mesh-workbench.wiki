# App Structure #

 - App_kernel
    - Viewer
       - vtk - after mapper
       - global visualisation properties
    - Model
       - vtk data structures
       - visualisation metadata (visibility, style etc).
       - unstructured grids (one or many?)


Core classes:

![Core Classes of das-mesh-workbench](dasmw_core_classes_v01.png)       


         
## Some Thoughts ##

`Model` should contain bunch of `MeshChunks`.

`MeshChunks` may be added to model and removed from model (and probably modified).
`MeshChunks` may be shown and hidden (only makes sense in the context of the `Model`).

Should it be possible to have `MeshChunk`, which does not belong to the Model?