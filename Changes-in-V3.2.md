**This document is work in progress for next release**

[SceneJS V3.2](http://scenejs.org) adds more capabilities for [custom node plugins](https://github.com/xeolabs/scenejs#custom-node-types), such as task tracking and pub/sub.

* Custom node types can signal start and completion/failure of asynch tasks (eg. data loading) - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithTasks)**
* Custom node types can publish data for subscribers - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithPublications)**
* RequireJS now built in to SceneJS, so that custom node types can load any 3rd-party libraries they need - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithRequire)**
* Cjustom node that imports geometry from Wavefront .OBJ - **[demo](http://scenejs.org/examples.html?page=importObj)**
* Custom node that captures and publishes images of the canvas - **[demo](http://scenejs.org/examples.html?page=screenshot)**