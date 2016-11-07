Project red depends on the following libraries and tools:

* [Premake5](https://github.com/premake/premake-core), for build generation
* [OpenGL](https://www.opengl.org/) (3.2+), for accelerated graphics
* [GL3W](https://github.com/skaslev/gl3w) (at least for windows - vs2015 targets), for OpenGL function loading
* [LibPNG](http://www.libpng.org/pub/png/libpng.html) for PNG image loading
* [ZLib](http://www.zlib.net/), by extension of LibPNG
* [SDL2](https://www.libsdl.org/download-2.0.php), as the main platform abstraction library

I will not be redistributing any of these libraries with Red, but each should be trivial to install.
It is possible that in the future, Red will no longer rely on SDL2, GL3W, LibPNG, or ZLib in any fashion, as these are all relatively mundane to implement independently, but that depends on the amount of time myself or anybody else is able to invest into the project. 