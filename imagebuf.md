An **imagebuf** node renders its subgraph to a hidden image buffer, which may then be referenced as a texture source by **[[texture]]** nodes. An imagebuf can do this continuously, refreshing the buffer with each frame, so that the buffer works as a live a sort of video feed of the subgraph.

As we'll show in this example, we typically put an imageBuf and it's consumer texture(s) in separate [[node - layer|scene layers]], ordering the layers so that the imageBuf is rendered before the texture(s). This ensures that the imageBuf has prepared the buffer in time for when the texture(s) require it.


![Texture captured from imagebuf and applied to cube](http://scenejs.wikispaces.com/file/view/imageBufTest1.jpg)


In the example below, we'll define the [[cube]] shown above, which has a texture that shows an animated image of a rotating [[teapot]]. We'll start by defining the teapot, wrapped in an imagebuf node which will capture it as a texture:

````javascript
{
    type: "layer",
    priority: 1,

    nodes: [
        {
            type: "imageBuf",
            id: "teapot-imagebuf",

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

The teapot will never be drawn directly to the screen. Instead, on each render of the scene graph, an image of it will be rendered to the image buffer managed by the imagebuf, using whatever viewing [[lookAt]] transform, [[camera]], [[light]]s, [[material]]s etc. are active (omitted for clarity here).

Now we'll define a cube, wrapped by a [[texture]] node that will obtain its texture from the imageBuf and apply it to the [[cube]].

````javascript
{
    type: "layer",
    priority: 2,

    nodes: [
        {
            type: "texture",
            layers: [
                {
                    imagebuf: "teapot-imagebuf",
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

==Further work== 

* Support picking within these textures
* Static-capture mode on imageBuf to suppress dynamic recapture