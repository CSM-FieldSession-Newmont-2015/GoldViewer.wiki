# What If We Had More Time?

## <a name="instancing"></a>Geometry Instancing

Often in graphics, we want to render the same shape or mesh multiple times, but with slight modifications. Popular examples are trees, rocks, and other background objects. Instead of loading the geometries over and over again, we load the base mesh once and use [geometry instancing](https://en.wikipedia.org/wiki/Geometry_instancing) to reuse that mesh with differences.

In Gold Viewer, we render some lines (axes, terrain, survey holes), and cylinders. The bulk of the GPU processing is spent on cylinders, so there's a lot of potential to speed load times by instancing the cylinder mesh, and passing all of the variations through buffers. Unfortunately, three.js r71 has no support for this. The current development branch, r72dev, however, does include support via [InstancedBufferGeometry](https://github.com/mrdoob/three.js/blob/dev/src/core/InstancedBufferGeometry.js) and [InstancedBufferAttribute](https://github.com/mrdoob/three.js/blob/dev/src/core/InstancedBufferAttribute.js). 

We believe this will be relatively easy, but somewhat time consuming, to incorporate. It involves writing our own shaders and a lot of care has to be taken when interpolating with the existing scene. For example, we can merge existing uniforms (for lights) with [UniformsUtils](https://github.com/mrdoob/three.js/blob/master/src/renderers/shaders/UniformsUtils.js), but this is new and will take time to get right.

We believe the time investment is more than worth while, but we've run out of time to invest. Using an instanced approach to rendering provides several benefits.
* **Improved load time.** With instancing, we don't create more geometries as we add cylinders. We simply add their properties (offset from origin, rotation, dimensions, etc.) to a buffer and pass it to the shaders. Early tests have 1.5 million cylinders (about 40 million vertices) loading in a second or two. Previous approaches took down the browser (or at least the tab). The bottleneck at this point is the GPU - CSM computers in a Marquez lab struggle to get 5 FPS with that many vertices, but the memory usage is smaller than our current approach to 120k vertices on Mt Pleasant South. By avoiding Javascript allocations (new Geometry, new Mesh, etc.) we save a lot of time and memory.
* We can **move logic into shaders**, which run as native code. We can skip rendering entire cylinders based on values passed to them - like their concentration, or their position in the ground - by passing "acceptable" bounds in as uniforms. We can pass the color as a uniform (since all gold minerals, for example, have the same base color) and then modify it by concentration. Brighter colors are richer. More transparent colors are not. We can limit visible cylinders to a certain depth. There's a lot of potential for interesting effects here. One major issue to consider is how this will interact with raycast tooltips. Moving the logic into shaders means replicating it in JavaScript for the raycaster, or changing how the raycaster works.

We currently have a proof-of-concept on a [new branch](https://github.com/CSM-FieldSession-Newmont-2015/GoldViewer/tree/instancing/instancing) to demonstrate how it could be implemented, and how it might right efficiently.

Relevant links:

1. [BufferdGeometry Instancing PR on three.js](https://github.com/mrdoob/three.js/pull/6242)

2. [Custom Shaders with threejs Uniforms, Textures, and Lighting](https://csantosbh.wordpress.com/2014/01/09/custom-shaders-with-three-js-uniforms-textures-and-lighting/) 
