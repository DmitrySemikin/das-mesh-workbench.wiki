# TODO #

- Simple integration of tetgen. Import surface or tet mesh.
  - Write tetgen input file.
  - Run tetgen with global settings.
  - Read resulting mesh and replace original one.
- Integrate some logging capabilities.
- Integrate some profiling capabilities.
- Basic viewer capabilities. Visualisation modes.
- Model with multiple mesh pieces (also multiple actors).
  Tree. Maybe property window. How Qt model-view architecture
  works?
- Deeper Tetgen integration. Background meshes. Local sizes.
  Loading input and output meshes simultaneously 
- More advanced viewer features. Sections and spatial element
  filters.
- See TODOs in the source code.
- Add possibility to save and load the mesh using native vtk
  format
- Add possibility to import surface meshes using existing
  VTK readers.
- Think, how to add possibility to group elements (or mayne also nodes and edges).
- Try to integrate volume meshers. Tetgen, gmesh, netgen, openfoam (both: snappyhexmesh and other one - tetrahedral).
- Search for surface remeshers.
- Do performance estimations. Check, how fast can a tetra-mesh be loaded with 1M 10M 100M elements.
- Replace all occurances std::string and char with u32string and char32_t
- Think, how to introduce automated tests
- Think, how to integrate some interpreter (python? java+groovy?)
- Think, how to separate GUI and kernel and introduce client-server architecture.
- Think, how to introduce parallelism (MPI?), what can be parallelized etc.

Maybe
- ? Maybe: Build or install Qt6. Try to build VTK with it. Try to build this app with those dependencies.


# Global Directions #

- Implement initial version of the application, which would provide very basic functionality
  and initial skeleton of architecture (probably even very poor).
- Think about build intfrastructure. Describe build on Windows and Linux. Would be nice to setup CI.
  Would be nice to provide binary (or easily buildable) packages with dependencies. Probably find out
  how to build not the whole Qt and not the whole VTK, but only the parts, which I use.
- Think about atuomated tests. This point together with the previous one should enable possibility
  to upgrade compilers, build toolchanins, library versions etc. This is epsecially relevant,
  because the development is expected to go quite slowly - most likely much solwer then most of the
  tools and libraries being used.
- ... and at some point I still want to start implementing real functionality.
- In line with second bullet - think about using gradle or some other build system instead of CMake.
  In fact, if conventions are followed well, I don't use any defines and just compile all source files
  in all the source directories (how to deal with include directories is still to be defined), then
  switching between build systems should not be a big deal. This should be a target.
- Try to structure the implementation that it can later be done scriptable. Probably expose python or
  some other high level API.


- Check Java wrapper of VTK. Try it. Maybe we could use it with gradle? Maybe we could do scription
  for our app in gradle or Java.


## Done

- +Build VTK with QT5 support
- +Build simple app (based on example), which can show something
  (use for it some vtk source, like cone or text).
