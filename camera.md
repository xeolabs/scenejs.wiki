A [[node]] subtype that defines a projection transform for its subgraph.

##Position and Orientation

A `camera` is aligned by nested it within a [[lookAt]] node as shown below. Typically this will be close to the root of a scene graph. This example has the `camera` oriented such that the local +X is to the right, the lens looks down the local -Z axis, and the top points up the +Y axis:

````javascript
SceneJS.createScene({

   id: "my-scene",

   nodes: [
       {
          type : "lookAt",
          eye  : { x: 0.0, y: 10.0, z: -10 },
          look : { y:1.0 },
          up   : { y: 1.0 },

          nodes: [
             {
                 type: "camera",
                 optics: {
                     type   : "perspective",
                     fovy   : 60.0,           // Horizontal field of view in degrees
                     aspect : 1.0,            // Aspect ratio of the field of view
                     near   : 0.10,           // Distance of the near clipping plane
                     far    : 10000.0         // Distance of the far clipping plane
                 },

                 nodes: [
                      // ... child nodes
                  ]
              }
          }
        }
    ]
})
````


##Optical Properties

As you saw above, a `camera` has an optics property that defines the way that it projects light to form the view. Supported types are: "perspective", "frustum" and "ortho".

###Perspective

Perspective projection embodies the appearance of objects relative to their distance from the view point. It implicitly defines a frustum that embodies the view volume. The example below sets the default properties for this projection:

````javascript
{
      type: "camera",
      id: "my-camera",

      optics: {
          type   : "perspective",
          fovy   : 60.0,           // Horizontal field of view in degrees
          aspect : 1.0,            // Aspect ratio of the field of view
          near   : 0.10,           // Distance of the near clipping plane
          far    : 10000.0         // Distance of the far clipping plane
      },

      // ... child nodes
}
````

###Frustum

Frustum projection is effectively the same as perspective, providing you with the ability to explicitly set the view frustum, which can be useful if you want it to be asymmetrical. The example below sets its default properties:

````javascript
{
      type: "camera",
      id: "my-camera",

      optics: {
          type   : "frustum",
          left   : -0.02,
          bottom : -0.02,
          near   :  0.1,
          right  :  0.02,
          top    :  0.02,
          far    :  1000.0
      },

      // ... child nodes
}

````

###Ortho

Orthographic, or parallel, projections consist of those that involve no perspective correction. There is no adjustment for distance from the camera made in these projections, meaning objects on the screen will appear the same size no matter how close or far away they are. The example below specifies the default view volume for orthographic projection:

````javascript
{
      type: "camera",
      id: "my-camera",

      optics: {
          type   : "ortho",
          left : -1.0,
          right : 1.0,
          bottom : -1.0,
          top : 1.0,
          near : 0.1,
          far : 1000.0
   },

   // ... child nodes
}
````