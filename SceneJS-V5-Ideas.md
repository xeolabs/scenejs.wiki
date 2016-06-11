Some ideas for SceneJS V5.

## Functionality to remove

Some functions in SceneJS turned out to be best done at the app layer, and should be removed from SceneJS:

- Remove [vertex sharing](http://scenejs.org/examples/index.html#optimization_vertexSharing)
- Remove [shared node cores](http://scenejs.org/examples/index.html#scenegraph_nodes_instancing)
- Remove ["tag" nodes](http://scenejs.org/examples/index.html#scenegraph_tags)

## API changes

- Change vector representations from ````{x: 3, y: 4, z: 2}```` to arrays, ie. ````[3,4,2]````
- Implement scene nodes as components that support inheritance [like in xeoEngine](https://github.com/xeolabs/xeoengine/blob/master/src/component.js)
- Remove on-demand plugin loading. That forces getting of nodes to be asynchronous, ie. ````myScene.getNode("foo", function(foo) { .. });````. Require that plugins be explicitly included JS files.

## Optimizations
- Schedule texture/geometry/matrix updates (and maybe scene recompilations) to a task queue

## Manual Mode
- I'd love to see SceneJS expose an API that allows more control over the render loop. A first step would be optionally not starting the render loop inside SceneJS when a scene is created; just expose the `Display.render` method so the calling application can use it to draw the scene in a render loop that lives in the application. Other key lifecycle moments that might be useful to control are scene compilation (already done) and state sorting. Allowing the application to control these expensive ops would allow people to really fine-tune rendering performance for the needs of their particular application. Perhaps there could be options like `autoRender`, `autoCompile`, `autoSort` that default to true, but that the application could set to false if it wants more control.

## Rethink the xform hierarchy
- The structure of having the xform node cores try to maintain their own separate hierarchy in the modelXform stack is problematic. The key issue that the xform **core** hierarchy requires knowledge of which xform **nodes** are going to be compiled, and that knowledge doesn't exist in the cores themselves. Maintaining integrity of this structure when there are a lot of dynamic scene graph updates required the creation of the fairly-ugly `_connect` and `_disconnect` methods that have to do scene graph traversals whenever any part of the scene graph is connected or disconnected to alert the xform **cores** that they will be re-compiled.