The `video` node is a [[node]] subtype which defines a video asset from which a [[texture]] node may dynamically sample its texture image, in effect creating a movie texture. Use these for complex animated textures, rolling clouds, animated bump maps etc.

* define the video node anywhere in the scene as long as it is defined before the [[texture]] - within a [[library]] node is ideal
* scenes containing `video` nodes will continuously redraw - SceneJS does a lazy redraw whenever any node state updates occur, which happens continuously on video nodes - something to be aware of when creating scenes for mobile devices with limited battery life
* the same `video` may be referenced by multiple [[texture]] nodes, which allows each [[texture]] to map a different portion of the `video` using different parameters - a sort of "video texture atlas" 

### Example

The example below defines a `video` and a [[texture]] that samples from it: 

![Video Texture](http://scenejs.wikispaces.com/file/view/video-texture.jpg)

_"Big Buck Bunny", (c) copyright Blender Foundation, [www.bigbuckbunny.org](www.bigbuckbunny.org)_

````javascript
//...

{
    type: "video",
    id: "my-video",
    src: "bunny.ogg"
},

//...

{
    type: "texture",
    id: "theTexture",

    layers: [
        {
            video: "my-video",
            blendMode: "multiply"
        }
    ],

    nodes: [
        {
            type: "material",
            baseColor:      { r: 0.5, g: 0.5, b: 0.5 },
            specularColor:  { r: 1.0, g: 1.0, b: 1.0 },
            specular:       0.2,
            shine:          6.0,

            nodes: [
                {
                    type: "cube"
                }
            ]
        }
    ]
}

//...
````