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

Should it be possible to have direct reference (e.g. pointer) to `MeshChuck` independently
of model and be able to operate on it (e.g. modify it)? Or should the modification
interface be only exposed via `Model`?

Mesh geometry information is relatively complex. If we want to the whole `MeshChunk` interface
be only exposed via `Model`, then we need some way of creating it. And this means, we
need some way of supplying geometrical information to it. It can be done in the form
of `vtkUnstructuredGrid`. But then one of the questions is: should it be copied by
the `Model`? Or should `Model` just incorporate given object?

Probably the answer is, that the mesh should be copied. This would also resolve the
question, if it is allowed to have two `MeshChunk`s, which rever to the same
`vtkUnstructuredGrid` object? If we copy `vtkUnstructuredGrid` on creation, then
this quesion is not relevant anymore - all `MeshChunk`s created by the `Model`
will have distinkt underlying `vtkUnstrcuturedGrid` objects.

How fast ist the `vtkUnstructuredGrid::DeepCopy()`? for 1M, 10M, 100M, 1G elements?
