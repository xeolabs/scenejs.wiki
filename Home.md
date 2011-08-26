**SceneJS 2.0** is a lean performance-oriented WebGL-based 3D engine for engineering and information visualisation applications in which the priority requirement is high FPS for thousands of individually pickable and articulated objects.

![Tron Tank Demo](http://scenejs.org/images/tron-tank.jpg)

For examples of what SceneJS can do, take a look at:

 * http://biodigitalhuman.com 
 * http://mybimshare.com 

## Key Features in V2.0:

 * [[JSON API]]
 * Lean and fast
 * Automatic shader generation
 * GPU state change minimisation
 * [fast picking](https://github.com/xeolabs/scenejs/wiki/Picking)
 * [shareable node cores](https://github.com/xeolabs/scenejs/wiki/Node-Cores)
 * [layer bins](https://github.com/xeolabs/scenejs/wiki/layer)
 * [render masking](https://github.com/xeolabs/scenejs/wiki/tag)
 * [geometry morphing](https://github.com/xeolabs/scenejs/wiki/morphGeometry)
 * text
 * [texture animation](https://github.com/xeolabs/scenejs/wiki/texture)
 * [render-to-texture](https://github.com/xeolabs/scenejs/wiki/imageBuf)
 * [color, specular, glow transparency and bump mapping](https://github.com/xeolabs/scenejs/wiki/texture)
 * arbitrarily clipping planes
 * [multi-layered textures](https://github.com/xeolabs/scenejs/wiki/texture)
 * texture atlas support
 * [multiple scenes per page](https://github.com/xeolabs/scenejs/wiki/Multiple-Scenes-in-a-Page)
 * debugging modes
 * messaging system
 * IoC service container
 * and more..

### Logical JSON API
SceneJS provides an almost pure JSON-based API that plays well with the rest of the application stack. JSON content is nice to export, store in a database (like CouchDB), transport across a network, transform, and read by humans.

[Read more >>](JSON API)

### Lean and fast
To efficiently support these core requirements, SceneJS omits features such as animation, physics and
visibility culling. However, since the result is a lean kernel through which it's very efficient to update
the states of objects, it's therefore practical to integrate your choice of third-party toolkits for these tasks,
such as TweenJS, JSBullet and jsBVH.

Under the hood, SceneJS is essentially an state-optimised draw list of WebGL calls with a simple scene
graph layered on top. As updates are made to the scene graph, SceneJS dynamically rebuilds the affected
portions of the draw list, while taking care of such things as shader generation, state minimisation and
depth ordering for transparency.

### Automatic Shader Generation
SceneJS automatically generates the shaders required to render the scene objects. For each geometry, SceneJS composes a shader program from the nodes that are defined above it in the scene graph, reusing shaders wherever possible. While this means that you don't have to think about GLSL, you can customise the shaders by injecting custom GLSL functions.

### GPU State Change Minimisation
SceneJS sorts its internal draw list to minimise the work done by the GPU. By ordering the objects by shader, texture, VBOs etc. it can avoid redundantly re-binding state to the GPU. Though SceneJS does a pretty good job of sorting, if you program your scene to share plenty of state between your objects, you can achieve some very fast results.

### Fast Picking
SceneJS optimises picking for fast mouseover effects such as highlight and tooltips, which are also
common requirements in visualisation systems. It does this by retaining pick buffers for re-reading,
rewriting them only when the view changes.

### Shared Node Cores
Traditionally, re-use within a scene graph is done by attaching nodes to multiple parents. For dynamically updated scenes this can have a performance impact when the engine must process multiple parent paths, so SceneJS takes an alternative approach with "node cores", a concept borrowed from OpenSG.

[Read more >>](https://github.com/xeolabs/scenejs/wiki/Node-Cores)

### Layer Bins
Scene nodes can be organised into ordered layer bins to control their rendering order. This is useful for doing transparency correctly; when we have multiple transparent objects in a scene, we can assign them to ordered layers to ensure that they are alpha-blended in the correct order, ensuring that the pixels of far objects exist in the framebuffer ready for near objects to blend with.

[Read more >>](https://github.com/xeolabs/scenejs/wiki/layer)

### Geometry Morphing
SceneJS allows you to define key frames for morphing of positions, normals, colors, and/or UV coordinates of geometry. As many frames may be defined as your video RAM will contain.

[Read more >>](https://github.com/xeolabs/scenejs/wiki/morphGeometry)

### Render-to-Texture
Scene subgraphs can be dynamically captured to an image buffer, which can be applied as textures within other parts of the scene. This is useful for approximating reflection and can also be used in conjunction with SceneJS extensible shaders to apply post-processing effects.

[Read more >>](https://github.com/xeolabs/scenejs/wiki/imageBuf)

### Multiple Scenes per Page
Multiple scene graphs can be created within the same JavaScript runtime environment, allowing us to update them concurrently and share JSON content between them.

[Read more >>](https://github.com/xeolabs/scenejs/wiki/)

### Lots of Texture Features
 * Animation - rotate, scale, translate, blending
 * Render-to-texture - render live portions of your scene to textures
 * Color, specular, glow transparency and bump mapping
 * Multi-layered textures with  blending

[Read more >>](https://github.com/xeolabs/scenejs/wiki/texture)

# Building

To build SceneJS, you'll need Java and ANT. Then at the same level as build.xml, type:

ant all

Create the "dist" directory, which will contain all the SceneJS libraries, JSDocs and examples.

If you are modifying the source code and testing it with a new example or your own project the following 
ant tasks which complete in just a couple of seconds may be helpful. These tasks do not clean the dist 
directory so previously-generated JSDocs will still available

ant package-lib

Create the "dist" directory and populate the lib directory with scenejs.js, scenejs.min.js, and the plugins and utils directories.

ant packge-examples

Create the "dist" directory and populate the lib directory and the examples directory.


# Resources

Website:
http://scenejs.org

Contributors:
http://scenejs.wikispaces.com/Contributors

Live examples:
http://scenejs.org/dist/curr/extr/examples/index.html

Wiki:
http://scenejs.wikispaces.com/

Facebook Group:
http://www.facebook.com/group.php?gid=350488973712

YouTube channel:
http://www.youtube.com/user/xeolabs

Twitter:
http://twitter.com/xeolabs

Google group:
http://groups.google.co.nz/group/scenejs?lnk=gcimh

Issue tracker:
http://bit.ly/9Cpzi0
