# Build #

 * Compiler (which version)
 * ? Additional build tools
 * CMake
 * Qt (only Widgets? Which exactly modules?)
 * VTK (which exactly modules?)


## How to distribute dependencies ##

Why using of some package manager and automated dependency 
delivery does not work so well for c++? (like e.g. with maven and java)?

With binary packages it does not work well not only because we
need to provide separate version for each os and compiler, but also many packages have so many configuration options, which
is vital to make those packages buildable in some platforms on a 
first place.

With source distributions there are also problems. Too many
different build systems. Some has additional non trivial
dependencies. Some are not open source at all or can be only
cross-compiled...

