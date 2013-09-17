**This document is work in progress for next release**

[SceneJS V3.2](http://scenejs.org) adds physics, frustum culling, detail culling and more capabilities for
[custom node plugins](https://github.com/xeolabs/scenejs#custom-node-types).

### New scene node types

* Physics - [demo](http://scenejs.org/examples.html?page=physicsBouncingSpheres), [documentation](physics)
* Frustum culling - visibility and detail - [demo](http://scenejs.org/examples.html?page=frustumDetailCulling), [documentation](detail-culling)
* Wavefront .OBJ import - [demo](http://scenejs.org/examples.html?page=importObj)
* Canvas capture - **[demo](http://scenejs.org/examples.html?page=canvasCapture)**

### Features

* Custom nodes can signal task progress (eg. data loading) - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithTasks)**
* Custom nodes can publish data through the API - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithPublications)**
* RequireJS now built in to SceneJS, so custom nodes can load 3rd-party dependencies - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithRequire)**

### Fixes
