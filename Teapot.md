The **teapot** node is a [[node]] subtype that embodies the geometry of the Newell Teapot.

From [Wikipedia](http://en.wikipedia.org/wiki/Utah_teapot): "The **[Utah teapot](http://en.wikipedia.org/wiki/Utah_teapot)** or **Newell teapot** is a 3D computer model which has become a standard reference object (and something of an in-joke) in the computer graphics community". Many graphics programs and frameworks feature their own teapot primitive, and SceneJS is no exception.

In the XeoLabs office, we even have our own [Melitta](http://en.wikipedia.org/wiki/Melitta) teapot, which is the very same kind that was sampled for John Newell's model:

![Teapot](http://scenejs.wikispaces.com/file/view/melitta-teapot.jpg/197416654/melitta-teapot.jpg)

Here's what the SceneJS **teapot** node looks like, with a single positional light source and some red material properties:

![Teapot with light](http://scenejs.wikispaces.com/file/view/pos-light.jpg/197359732/pos-light.jpg)

##Usage Example

The example below shows how to render our **teapot** node (look for the teapot node near the end of this listing). Just link your Web page to the latest SceneJS library, make a canvas element with ID "my-canvas", cut and paste this into a script tag, and you're in business:

````javascript
SceneJS.createScene({
     id: "my-scene",                    
     canvasId: 'my-canvas',

     nodes: [
       {
         type: "lookAt",
         eye  : { x: -1.0, y: 0.0, z: 15 },
         look : { x: -1.0, y: 0, z: 0 },
         up   : { y: 1.0 }

         node: [
           {
             type: "camera",
             optics: {
               type: "perspective",
                fovy   : 55.0,
                aspect : 1.0,
                near   : 0.10,
                far    : 1000.0
             },

             nodes: [
               {
                 type:  "light",
                 mode:  "dir",
                 color: { r: 1.0, g: 1.0, b: 1.0 },
                 dir:   { x: 1.0, y: -1.0, z: 1.0 }
               },

               {
                 type:  "light",
                 mode:  "dir",
                 color: { r: 1.0, g: 1.0, b: 1.0 },
                 dir:   { x: -1.0, y: -1.0, z: -3.0 }
               },

               {
                 type:  "rotate",
                 id:    "yaw",         // ID for node
                 y:     1.0,           // Rotate about Y-axis
                 angle: 0.0,

                 nodes: [
                   {
                     type:  "rotate",
                     id:    "pitch",   // ID for node
                     x:     1.0,       // Rotate about X-axis
                     angle: 0.0,

                     nodes: [

                       /*------------------------------------------
                        * The teapot node
                        *----------------------------------------*/

                       {
                          type:   "teapot"
                       }
                     ]
                   }
                 ]
               }
             ]
           }
        ]
    });

SceneJS.scene("the-scene").start();

````