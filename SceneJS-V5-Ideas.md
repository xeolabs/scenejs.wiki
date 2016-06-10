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
- Schedule texture/geometry/matrix updates to a task queue
- Likewise maybe schedule scene recompilations