An `frameBuf` is a [[node]] subtype that renders its subtree to an off-screen frame buffer.

To render a portion of your scene to a texture, wrap it in an `frameBuf` node, then subscribe to that `frameBuf` with a [[texture]] node. Multiple [[texture]]s can subscribe to the same `frameBuf`.

The `frameBuf` will continuously refresh its subscriber [[texture]]s with each frame, in effect working as a sort of live video feed of its subgraph.

As we'll show in this example, we typically put an `frameBuf` and it's consumer [[texture]](s) in separate [[layer]]s, ordering the layers so that the `frameBuf` is rendered before the [[texture]](s). This ensures that the `frameBuf` has prepared the buffer in time for when the [[texture]](s) require it.


![Texture captured from frameBuf and applied to cube](http://scenejs.wikispaces.com/file/view/imageBufTest1.jpg)


In the example below, we'll define the [[cube]] shown above, which has a texture that shows an animated image of a rotating [[teapot]]. We'll start by defining the teapot, wrapped in an frameBuf node which will capture it as a texture:

````javascript
{
    type: "layer",
    priority: 1,

    nodes: [
        {
            type: "frameBuf",
            id: "teapot-frameBuf",

            nodes: [
                {
                    type:  "rotate",
                    id:    "my-rotate",
                    angle: 0,
                    y :    1,

                    nodes: [
                        {
                           type: "teapot"
                        }
                    ]
                }
            ]
        }
    ]
    //...
}
````

The teapot will never be drawn directly to the screen. Instead, on each render of the scene graph, an image of it will be rendered to the image buffer managed by the frameBuf, using whatever viewing [[lookAt]] transform, [[camera]], [[light]]s, [[material]]s etc. are active (omitted for clarity here).

Now we'll define a cube, wrapped by a [[texture]] node that will obtain its texture from the frameBuf and apply it to the [[cube]].

````javascript
{
    type: "layer",
    priority: 2,

    nodes: [
        {
            type: "texture",
            layers: [
                {
                    frameBuf: "teapot-frameBuf",
                    blendMode: "multiply"
                }
            ]
        }
    ],

    nodes: [
        {
            type: "cube"
        }
    ]
}
````

If we now run the [[scene]] that contains these nodes, while incrementing the angle of the teapot´s rotation with each frame, our scene will render the cube with a texture that shows an animated image of the teapot.

````javascript
var scene = SceneJS.scene("the-scene");

var rotate = scene.findNode("my-rotate");

scene.start({
    idleFunc: function() {
        rotate.inc("angle", 1);
    }
});
````

## Further work

* Support picking within these textures
* Static-capture mode on frameBuf to suppress dynamic recapture