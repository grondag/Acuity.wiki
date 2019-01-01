## What do I get that I don't get with BakedModel.getQuads?

* Multi-layer rendering (up to three layers) with no risk of Z-fighting, and individual control of lighting, cutout and mipmap in each texture layer.
* Lighting can be standard world lighting, full emissive, or custom light map. Again, lighting can be controlled separately for each texture layer.
* Custom shaders.
* Shaders, lighting and everything else is specified separately for each quad in a model. 

## Wait, this is a shader mod?
Yes, when the API is enabled all block rendering happens via shaders.  The default shaders emulate normal Minecraft rendering with extensions to support the features mentioned above.  But mod authors could implement whatever features they want. A small gals library is provided to make it easy to get standard texture lookup and lighting.

In the future I'd like to implement an enhanced lighting model. Mods that use the API and standard shader library functions should render correctly with improved lighting. 

## How can all this be performant?

Shaders aren't inherently slow. Things that _do_ damage performance are:
* Memory Allocation and Transfer 
* GL State Changes
* Excessive, small draw calls

The API design and implementation will implement the following optimizations....

### Consumer Interface 
Models implement a Producer interface and received a thread-local Consumer instance, to which they pass only primitives.  At no point is the Producer required to instantiate a new object. Statically baked models will simply iterate their vertex data and pass it to the consumer. 

The benefit here is to dynamic models (and Block Entity Renderers) that generate or modify vertex data on each pass.  Those models can implement no- or low-garbage techniques for vertex production because they are not required to instantiate anything for the consumer. This in turn minimizes stuttering due to garbage collection.

Similarly, the consumer is well-positioned to cache data needed by models and will do lazy lookups wherever feasible.

### Single-Pass Producer
During chunk rebuilds, model consumers are only called once to output all block render layers in a single pass.  This has caching and LOR benefits for both the producer (model) and consumer (vertex lighter and bufferer) when there are multiple block render layers in the same model. For example, face occlusion tests can be performed once

### Minimal, fixed vertex formats
The API supports only three vertex formats - one for each texture depth. Vertex attribute rebinds are expensive and this limits rebinds to three per render region. (See below.)

### Vertex Array Objects

### Render Regions
Authors have considerable flexibility for populating this data ancustom shaders for how this data is 

### Per-chunk vertex buffers

### Efficient, off-thread buffer transfer
The vertex consumer methods accepts complete vertices with single method calls and holds only minimal transient data in per-thread instance.  Quads are then routed to specialized data structures that collect quads for each active vertex format. in-use combination of vertex format and pipe before buffering. These arrays allow Profiling has shown buffer transfers

### Two-pass render


, which has a single method.  The met
## What about transparency?

## Are block render layers still a thing?


###How do I use it?