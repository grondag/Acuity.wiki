### What do I get that I don't get with BakedModel.getQuads?

* Multi-layer rendering (up to three layers) with no risk of Z-fighting, and individual control of lighting, cutout and mipmap in each texture layer.
* Lighting can be standard world lighting, full emissive, or custom light map. Again, lighting can be controlled separately for each texture layer.
* Custom shaders.
* Shaders, lighting and everything else is specified separately for each quad in a model. 

### Wait, this is a shader mod?
Yes, when the API is enabled all block rendering happens via shaders.  The default shaders emulate normal Minecraft rendering with extensions to support the features mentioned above.  But mod authors could implement whatever features they want. A small gals library is provided to make it easy to get standard texture lookup and lighting.

In the future I'd like to implement an enhanced lighting model. Mods that use the API and standard shader library functions should render correctly with improved lighting. 

###How can all this be performant?

Shaders aren't inherently slow. Things that _do_ damage performance are:
* Memory allocation and transfer overhead 
* GL State Changes
* Excessive, small draw calls

Each of these is addressed in its own section, below.

###What about transparency?

###How do I use it?