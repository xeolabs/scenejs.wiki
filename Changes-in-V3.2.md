**This document is work in progress for next release**

[SceneJS V3.2](http://scenejs.org) adds more capabilities for [custom node plugins](https://github.com/xeolabs/scenejs#custom-node-types), such as task tracking and pub/sub.

* More custom node capabilities
  * Asynch task monitoring on custom nodes - basically where custom node types can signal start and completion/failure of asynchronous tasks (such as loading some data for themselves etc) - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithTasks)**
  * Publication of data by custom nodes - where custom node types can publish things for subscribers - **[demo](http://scenejs.org/examples.html?page=customNodeDefWithPublications)**

* File import
 * Wavefront .OBJ import - **[demo](http://scenejs.org/examples.html?page=importObj)**