[SceneJS V3.1](http://scenejs.org) adds more capabilities via [custom node plugins](https://github.com/xeolabs/scenejs#custom-node-types), such as skyboxes, heightmaps and geometry prims.

* Plugins for primitive node types - **[demo](http://scenejs.org/examples.html?page=torusNodePrim)**
* Heightmap plugins - **[demo](http://scenejs.org/examples.html?page=customHeightmap)**
* Skybox plugins - **[demo](http://scenejs.org/examples.html?page=cloudySeaSkybox)**
* Fog effect node - **[demo](http://scenejs.org/examples.html?page=customNodesFog)**
* Show/hide objects using regular expressions - **[demo](http://scenejs.org/examples.html?page=renderMasking)**
* Load progress popups, enabled by default, which you can [disable via configs](http://scenejs.org/examples.html?page=statusPopupsConfig)
* Removed SceneJS.OrbitControls from examples, replaced with custom [cameras/orbit](https://github.com/xeolabs/scenejs/blob/V3.1/api/latest/plugins/node/cameras/orbit.js) node type
* Explicitly [set plugin path config](https://github.com/xeolabs/scenejs#serving-plugins-yourself) for all examples so they can be run offline
* Changed API for SceneJS.Node "rendered" event handling
* Reorganised the [plugins directory](https://github.com/xeolabs/scenejs/tree/V3.1/api/latest/plugins)

**Shouts out to:**
* [aqiruse](https://github.com/aqiruse) for initial work on the heightmap
* [hipshot](http://www.mapcore.org/user/13891-hipshot/) for the sweet skymap textures

![](http://scenejs.org/images/heightMapWithFog.jpg)