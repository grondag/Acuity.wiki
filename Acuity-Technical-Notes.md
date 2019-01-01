### What do I get that I don't get with BakedModel.getQuads?

* Multi-layer rendering (up to three layers) with no risk of Z-fighting, and individual control of lighting, cutout and mipmap in each texture layer.
* Lighting can be standard world lighting, full emissive, or custom light map. Again, lighting can be controlled separately for each texture layer.
* Custom shaders.
* Shaders, lighting and everything else is specified separately for each quad in a model. 

### Wait, this is a shader mod?
Yes, when the API is enabled all block rendering happens via shaders.  The default shaders emulate normal Minecraft rendering with extensions to support the features mentioned above.  But mod authors could implement whatever features they want. A small gals library is provided to make it easy to get standard texture lookup and lighting.

In the future I'd like to implement an enhanced lighting model. Mods that use the API and standard shader library functions should render correctly with improved lighting. 

### How can all this be performant?

Shaders aren't inherently slow. Things that _do_ damage performance are:
* Memory Allocation and Transfer 
* GL State Changes
* Excessive, small draw calls

Each of these is addressed in its own section, below.

### Avoiding Memory Transfer and Allocation Overhead

**Consumer Interface** 
Models implement a Producer interface and received a thread-local Consumer instance, to which they pass only primitives.  At no point is the Producer required to instantiate a new object. Statically baked models will simply iterate their vertex data and pass it to the consumer. 

The benefit here is to dynamic models (and Block Entity Renderers) that generate or modify vertex data on each pass.  Those models can implement no- or low-garbage techniques for vertex production because they are not required to instantiate anything for the consumer.

Similarly, the consumer is well-positioned to cache data needed by models and will do lazy lookups wherever feasible.


, which has a single method.  The met
###What about transparency?

###How do I use it?