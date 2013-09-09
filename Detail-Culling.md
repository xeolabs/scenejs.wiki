[![](http://scenejs.org/images/lod1.png)](http://scenejs.org/examples.html?page=frustumDetailCulling) | [![](http://scenejs.org/images/lod2.png)](http://scenejs.org/examples.html?page=frustumDetailCulling) | [![](http://scenejs.org/images/lod3.png)](http://scenejs.org/examples.html?page=frustumDetailCulling) | [![](http://scenejs.org/images/lod4.png)](http://scenejs.org/examples.html?page=frustumDetailCulling) 
----|----|----|---
Distant bodies culled | Body comes closer | Body detail increases | Body detail level increase more 

## Contents
* [Overview](https://github.com/xeolabs/scenejs/wiki/Physics#overview)
* [Creating a Frustum Culling Body](https://github.com/xeolabs/scenejs/wiki/Physics#creating-a-detail-culling-body)
 * [Box-shaped Body](https://github.com/xeolabs/scenejs/wiki/Physics#box-shaped-body)
 * [Sphere-shaped Body](https://github.com/xeolabs/scenejs/wiki/Physics#sphere-shaped-body)
* [Body Extents](https://github.com/xeolabs/scenejs/wiki/Physics#body-extents)
* [Physics Materials](https://github.com/xeolabs/scenejs/wiki/Physics#physics-materials)
* [Configuring a Physics System](https://github.com/xeolabs/scenejs/wiki/Physics#configuring-a-physics-system)
* [Physics Primitives](https://github.com/xeolabs/scenejs/wiki/Physics#physics-primitives)
 * [Teapot Primitive](https://github.com/xeolabs/scenejs/wiki/Physics#teapot-primitive)
 * [Box Primitive](https://github.com/xeolabs/scenejs/wiki/Physics#box-primitive)
 * [Sphere Primitive](https://github.com/xeolabs/scenejs/wiki/Physics#sphere-primitive)
 * [Plane Primitive](https://github.com/xeolabs/scenejs/wiki/Physics#plane-primitive)
* [Switching Physics Engines](https://github.com/xeolabs/scenejs/wiki/Physics#switching-physics-engines)
* [Roadmap](https://github.com/xeolabs/scenejs/wiki/Physics#roadmap)

## Overview
[SceneJS](http://scenejs.org) supports rigid-body physics through a collection of special node types which may be inserted into scene graphs to define physical behaviours (ie. coordinate system transformations) for child nodes. Physical simulations may be run across multiple systems, with each system running within an engine on a separate worker thread. This means that when one physics system is overloaded, it will not starve the rendering thread and other physics systems. The physics engines are pluggable - they are [JigLibJS](https://github.com/supereggbert/JigLibJS) by default, but may be easily replaced with alternatives such as [AmmoJS](https://github.com/kripken/ammo.js), [CannonJS](http://schteppe.github.io/cannon.js/), or even with a proxy to a high-performance server-based engine. 

![](http://scenejs.org/images/physics.png)

## Creating a Detail Culling Body

The ```frustum/lod``` node encloses its child nodes in a World-space bounding box and enables the appropriate child for the box's current projected 2D canvas size. 

As shown in the example below, we configure the node with a 2D size threshold for each child node, given in property ```sizes```. When the boundary's projected size falls below the first of these thresholds, then no child will be enabled. When the projected size is between the first and second thresholds, the first child is enabled, when between the second and third thresholds, the second child is enabled, and so on.

An unlimited number of child nodes and size thresholds are supported.

By default, all of the children are disabled when the bounding box falls outside the view frustum, but using the optional ```frustumCull``` property we can disable that behaviour in order to cull the children solely on the projected box size, which actually works regardless of which direction the box is in with regard to the viewing direction. This is useful for disabling distant sound effects etc.

Example:
```javascript
someNode.addNode({
   type: "frustum/lod",

   // World-space axis-aligned bounding box
   min: [xPos - 8, yPos - 3, zPos - 5],
   max: [xPos + 8, yPos + 6, zPos + 5],

   // Size thresholds, one for each child node, in ascending 
   // order for size, unlimited number
   sizes: [
      50, 250, 350 // More as required... 
   ],

   // Option to show the boundary as a wireframe box for debugging - default false
   showBoundary: false,

   // Option to disable all child nodes when the bounding box 
   // falls outside the view frustum - true by default
   frustumCull: true,

   // A child node for each size, in ascending order of 
   // detail, unlimited number
   nodes: [

      // Detail level #1 (lowest)
      // A light blue box

      {
         type: "material",
         color: {
            r: 0.6,
            g: 0.6,
            b: 1.0
         },

         nodes: [

            {
               type: "translate",
               x: xPos,
               y: yPos,
               z: zPos,

               nodes: [{
                  type: "scale",
                  x: 4,
                  y: 3,
                  z: 4,
                  nodes: [

                     // Box primitive, implemented by plugin at
                     // http://scenejs.org/api/latest/plugins/node/prims/box.js
                     {
                        type: "prims/box"
                     }
                  ]
               }]
            }
         ]
      },

      // Detail level #2 (middle)
      // A medium-blue sphere

      {
         type: "material",
         color: {
            r: 0.5,
            g: 0.5,
            b: 1.0
         },

         nodes: [{
            type: "translate",
            x: xPos,
            y: yPos,
            z: zPos,

            nodes: [{
               type: "scale",
               x: 1.0,
               y: 0.7,
               z: 1.0,

               nodes: [

                  // Sphere primitive, implemented by plugin at
                  // http://scenejs.org/api/latest/plugins/node/prims/sphere.js
                  {
                     type: "prims/sphere",
                     radius: 5,
                     latitudeBands: 16, // A fairly low-rez sphere
                     longitudeBands: 16
                  }
               ]
            }]
         }]
      },

      // Detail level #3 (highest)
      // A dark blue teapot

      {
         type: "material",
         color: {
            r: 0.3,
            g: 0.3,
            b: 1.0
         },

         nodes: [{
            type: "translate",
            x: xPos,
            y: yPos - 2.5,
            z: zPos,

            nodes: [{
               type: "scale",
               x: 2.5,
               y: 2.5,
               z: 2.5,

               nodes: [

                  // Teapot primitive, implemented by plugin at
                  // http://scenejs.org/api/latest/plugins/node/prims/teapot.js
                  {
                     type: "prims/teapot"
                  }
               ]
            }]
         }]
      }

      // Mode children as required..
   ]
});
```

## Implementation 

* The ```frustum/cull``` node is implementated by this [custom node plugin](http://scenejs.org/api/latest/plugins/node/frustum/lod.js). That actually extends (wraps) a basic [ [```frustum/body```](http://scenejs.org/api/latest/plugins/node/frustum/lod.js) node type, which provides a low-level ability to subscribe to frustum intersection and 2D size updates on the bounding box.
* For performance, culling is distributed across multiple [culling engines](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullEngine.js), each running within its own [worker thread](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullWorker.js). Each or those workers is proxied by a [system](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullSystem.js) which the ```frustum/cull``` nodes integrate with, and those systems are managed in a load-balanced [pool](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullSystemPool.js).

* [Culling engine implementation](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullEngine.js)
* Each [culling worker](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullWorker.js) wraps 
* [Culling system](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullSystem.js)
* [Culling system pool](http://scenejs.org/api/latest/plugins/lib/frustum/frustumCullSystemPool.js)

## Roadmap

