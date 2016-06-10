Some ideas for SceneJS V5.

- Remove [vertex sharing](http://scenejs.org/examples/index.html#optimization_vertexSharing)
- Remove [shared node cores](http://scenejs.org/examples/index.html#scenegraph_nodes_instancing)
- Remove ["tag" nodes](http://scenejs.org/examples/index.html#scenegraph_tags)
- Change vector representations from ````{x: 3, y: 4, z: 2}```` to arrays, ie. ````[3,4,2]````
- Make nodes components that can be inherited from, [like xeoEngine's](https://github.com/xeolabs/xeoengine/blob/master/src/component.js)
- Schedule expensive things like texture/geometry creation and math to execute within a per-frame budget.