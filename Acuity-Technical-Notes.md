## What do I get that I don't get with BakedModel.getQuads?

* Multi-layer rendering (up to three layers) with no risk of Z-fighting, and individual control of color, lighting, cutout and mipmap in each texture layer.
* Lighting can be standard world lighting, full emissive, or custom light map. Again, lighting can be controlled separately for each texture layer.
* Custom shaders.
* Shaders, lighting and everything else can be specified separately for each quad in a model. 

## Wait, this is a shader mod?
Yes, when the API is enabled all block rendering happens via shaders.  The default shaders emulate normal Minecraft rendering with extensions to support the features mentioned above.  Most mod authors will never need to learn GLSL or write custom shaders.

But mod authors _can_ implement custom shaders if they want, and shaders are no longer limited to Block Entity Renderers. A small GLSL library is provided to make it easy to get standard texture lookup and lighting.  Large number of shaders are not encouraged as it will tend to increase draw calls.

In the future I may implement an enhanced lighting model. Mods that use the API and provided shader library should render correctly with improved lighting. 

## How can all this be performant?

Shaders aren't inherently slow. Things that _do_ damage performance include:
* Memory Allocation and Transfer 
* GL State Changes
* Excessive, small draw calls

To ensure good performance, the API will implement the following optimizations....

### Consumer Interface 
Models implement a Producer interface and received a thread-local Consumer instance, to which they pass only primitives.  At no point is the Producer required to instantiate a new object. Statically baked models will simply iterate their vertex data and pass it to the consumer. 

The benefit here is to dynamic models (and Block Entity Renderers) that generate or modify vertex data on each pass.  Those models can implement no- or low-garbage techniques for vertex production because they are not required to instantiate anything for the consumer. This in turn minimizes stuttering due to garbage collection.

Similarly, the consumer is well-positioned to cache data needed by models and will do lazy lookups wherever feasible.

### Fast Nominal Path
The API will implement optimized, special-case handlers for conventional Minecraft models and quads that contain arrays of pre-baked vertex data in standard Minecraft item or block formats. (But those models will be limited to single-layer renders with default shaders.)

### Single-Pass Producer
During chunk rebuilds, model consumers are only called once to output all block render layers in a single pass.  This has caching and LOR benefits for both the producer (model) and consumer (vertex lighter and bufferer) when there are multiple block render layers in the same model. For example, face occlusion tests can be performed once.

### Minimal, fixed vertex formats
The API supports only three vertex formats - one for each texture depth. Vertex attribute rebinds are expensive and this limits rebinds to three per render region. (See below.)

Lightmap and normal coordinates are packed to single byte components to keep vertex size reasonable (32 bytes for single layer) and to create space for control information for texture blending and lighting. 

Authors still have considerable flexibility for populating this data and for how they use it in their shaders.  The consumer provides methods for sending raw data for the lighting and normal bytes when those aren't needed.

### Vertex Array Objects
On supporting hardware, vertex binding is done via Vertex Array Objects.

### Two-pass render
The CUTOUT and MIPPED_CUTOUT layers are rendered with the SOLID layer in a single pass.  Mipmap and cutout are handled in the shader. This reduces buffer count, bind count, and draw count, plus offers much more flexibility in how texture blending happens.

### Render Regions
Vertex coordinates are packed relative to a 256x256x256 "render region" instead of a 16x16x16 render "chunk." The same draw order is maintained but in most cases the matrix uniform remains valid across many draw calls. Matrix transforms are handled in shader using uniforms vs GL state changes.

### Per-chunk/layer vertex buffers with optimized draw sequence
All solid/cutout vertices for a given chunk are packed into the same vertex buffer sorted by vertex format and pipeline.  This gives a single buffer bind for each chunk, no more than three vertex attribute binds (via VAO if possible) per chunk, and a single program activation and draw call per pipeline present in the chunk.  There is some minor loss of fragment culling efficiency with this approach, but only within the same chunk (so not very much.)

Translucent chunks are the same, with the complication that transparency sort order must be maintained.  The implementation correctly handles transparency sorting and tracks interleaving of pipelines and formats within the chunk buffer and activates/binds accordingly. The sort implementation is performant.

While multiple translucent pipelines in the same chunk can result in additional binds/program changes to get perspective-correct rendering, recall that conventional approaches employ additional translucent quads for multi-layer block rendering. This approach reduces quad count and translucency sort volume overall vs that alternative. 

### Efficient, off-thread vertex packing
The vertex consumer methods have large signatures to accept complete vertices with a single method call and holds only minimal transient state in a per-thread instance.  Each quad is routed to specialized data structures that sort by vertex format and pipeline using static index lookups. Vertices are then bulk-transferred to a byte buffer in the optimal format/pipeline render sequence to be ready for upload to the GPU. Testing has shown that vertex accumulation and manipulation is more efficiently done in plain old primitive (int) arrays vs direct to the byte buffer. All of this is done off the main thread. 

### Buffer/Array Reuse
All GL buffers, arrays and helper objects are pooled/ThreadLocal and reused as much as feasible to reduce allocation overhead and garbage collection.

### Standard Uniforms, restrictions on custom uniforms
Mod authors can define custom uniforms but must provide a callback function for uniform update and have no direct control over _when_ the uniform is updated.  Uniforms can be updated once per frame, once per tick, or once on load. The API caches values and ensured uniform uploads only occur when values have changed. 

There is not and never will be a uniform that is updated _per-block._ 

This is done to minimize instances of mod authors doing stupid, performance-destroying things with uniforms.

### Experimental: Fixed VBO sizes with Orphaning
Earlier implementations showed some minor benefit from using a small number of fixed size vertex buffers in each frame and packing data from multiple chunks. The idea was to allow the GPU to recycle buffer allocations more efficiently. Challenges included synchronization, wasted space and/or splitting chunk buffers.  May revisit depending on what Mojang does in 1.14.  

### Experimental: Memory-Mapped Vertex Buffers
Earlier implementations showed some benefit from using memory mapped buffers to handle chunk _upload_ off the main thread, with only the buffer flush happening on-thread.  However, doing this in OpenGl 2.1 without persistent memory-mapped buffers is downright janky. May revisit depending on what Mojang does in 1.14.  

## How do I use it?
**For block renders:**

1) Implement BlockVertexProvider on your model. 

That's it. BlockVertexProvider is a single method. You'll need to examine and understand BlockVertexConsumer so that you can provide your vertices correctly.  

**For custom shaders:**

Get a reference to the PipelineManager via RenderRuntime and use the methods on that class to create a RenderPipeline.  Activate that pipeline for your quad via the BlockVertexConsumer.setPipeline method. 
You can create custom uniforms using the RenderPipeline instance once you have it.

You'll need to write GLSL code for your shader.  See the default shaders for examples. The API will prepend the provided standard libraries to your shaders before they are compiled. You are limited to GLSL 120 to ensure cross-platform compatibility.

## How will Block Entity Renderers work?
Block entity renderers will the same, except your vertices will be uploaded to a vertex buffer and drawn the same frame. You can use the same pipelines, lighting/texture options, etc.

The API will sort quads from all BER providers before buffering to GPU so that each vertex format and pipeline combination can be drawn in a single call.

One potential optimization: BER providers may be able to specific a multi-frame refresh frequency, like "1x per tick", or "1x per second."  Buffers for those provider can be re-rendered for several frames before being refreshed.