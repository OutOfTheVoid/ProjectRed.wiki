**( Up one level: [Root](https://github.com/OutOfTheVoid/ProjectRed/wiki/Documentation:-Root) )**

Overview
--------
**RAUX** is the **R**esource **A**cquisition and **U**tility library (**X**)

It is a class library designed to make loading and parsing implemented file formats easy.

The overall namespace is defined in [RAUX/RAUX.h](https://github.com/OutOfTheVoid/ProjectRed/blob/master/include/RAUX/RAUX.h)

the define `RAUX_XENON_INTERFACE` in `RAUX.h` configures whether or not RAUX should interface with and depend on [Xenon](https://github.com/OutOfTheVoid/ProjectRed/wiki/Documentation:-Xenon).


Classes and namespaces in the `RAUX` namespace:
-----------------------------------------------
* **`File`**: Represents a binary file
* **`FLACFile`**: Represents a read-only _Free Lossless Audio Codec_ file
* **`FragmentShaderFile`**: Represents a read-only _GLSL_ fragment shader file ( can interface with `Xenon::FragmentShader` )
* **`PNGFile`**: Represents a read-only _PNG_ file
* **`STLFile`**: Represents a read-only 3D _STL_ file
* **`TextFile`**: Represents a read-only text file
* **`VertexShaderFile`**: Represents a read-only _GLSL_ vertex shader file ( can interface with `Xenon::VertexShader` )
* **`WAVFile`**: Represents a read-only _Waveform Audio File Format_ file