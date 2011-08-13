A **texture** node textures the [[material]] properties of [[geometry]] nodes contained within its subgraph.

It may specify multiple texture layers, applied in the order specified. The layers may be applied to various [[material]] and [[geometry]] target properties, using different source images and parameters, and may be independently rotated, translated and scaled.

[[Material]] properties that may be texture targets:
* **baseColor** for colour mapping,
* **specular** for specular mapping,
* **alpha** for transparency mapping
* **emit** for glow mapping

[[Geometry]] properties that may be texture targets:
* **normals** for bump mapping

##Basic Colour Mapping

To demonstrate how to do basic colour-mapping using a texture, we'll create the cube below. We'll apply one texture layer, an image of General Zod, to the diffuse ("baseColor") material property of a cube geometry:

![Colour mapping](http://scenejs.wikispaces.com/file/view/zod-texture.jpg)

To show the available attributes on a texture layer, we'll we'll specify all of the attributes, setting most of them to their default values. Only the layer's image URL is mandatory. We'll also rotate, translate and scale the layer a bit in the Animation section further down the page.

````javascript
{
    type: "material",
    baseColor: { r: 1.0, g: 1.0, b: 1.0 },

    nodes: [
        {
            type: "texture",
            layers: [
                {
                    // Only the image URI is mandatory:

                    uri:"http://scenejs.org/library/textures/misc/zod.jpg",

                    // Optional params:

                    applyTo: "baseColor",                  // Options so far are
                                                           //      “baseColor” (default),
                                                           //      “specular” for specular mapping
                                                           //      "alpha" for transparency mapping
                                                           //      "emit" for glow mapping
                                                           //      and "normals" for bump mapping

                    minFilter: "linear",                   // Options are ”nearest”,
                                                           //      “linear” (default),
                                                           //      “nearestMipMapNearest”,
                                                           //      ”nearestMipMapLinear” or
                                                           //      “linearMipMapLinear”

                    magFilter: "linear",                   // Options are “nearest” or
                                                           //      “linear” (default)

                    wrapS: "repeat",                       // Options are “clampToEdge” (default)
                                                           //      or “repeat”

                    wrapT: "repeat",                       // Options are "clampToEdge” (default)
                                                           //      or “repeat”

                    isDepth: false,                        // Options are false (default) or true
                    depthMode:"luminance"                  // (default)
                    depthCompareMode: "compareRToTexture", // (default)
                    depthCompareFunc: "lequal",            // (default)
                    flipY: false,                          // Options are true (default) or false
                    width: 1,
                    height: 1,
                    internalFormat:"lequal",               // (default)
                    sourceFormat:"alpha",                  // (default)
                    sourceType: "unsignedByte",            // (default)
                    blendMode: "multiply",                 // Options are "add" (default) or
                                                           //      "multiply"

                    // Optional transformations to apply to geometry UV coordinates
                    // before they are mapped to the texture. Note that these
                    // will have some performance overhead.

                    rotate: {            // Currently textures are 2-D, so only
                                         //      rotation about Z makes sense
                        z: 45.0
                    },

                    translate : {
                        x: 10,
                        y: 0,
                        z: 0
                    },

                    scale : {
                        x: 1,
                        y: 2,
                        z: 1
                    }
                }
            ],

            nodes: [
                {
                    type: "cube"
                }
            ]
        }
    ]
}
````

##Animation

###UV Transformation

Once a texture is created, the transformation attributes of the layers may be updated to animate their textures. Other attributes are not updateable, since they would require re-creation of the textures.
* This only works on texture layers that were defined with scale, translate and/or rotate properties
* These transformations are not applied to the actual texture image. Instead, they are applied to the [[geometry]] UV coordinates as those are mapped to the texture, which can be a little misleading at first. Therefore, as we increase scale factors, for example, then the apparent size of the applied texture will decrease.

Lets adjust the scale and rotation of our texture layer:

````javascript
SceneJS.withNode("theTexture").set("layers", {
    "0": {
        scale: {
            x: 1.2,
            y: 2.4
        },
        rotate: 55.0
    }
});
````

##Texture Layers

Now to show off multi-layer textures, we'll model the planet Earth as shown below, using colour, specular and emission maps. Notice how the shininess is only on the water, and the glowing points of the city lights on the dark side of the sphere.


![Texture layers](http://scenejs.wikispaces.com/file/view/earth-textured.jpg)


This Earth consists of a sphere [[geometry - Defining Shapes|geometry]], wrapped in a [[material - Defining How a Surface Reflects Light|material]] node to define diffuse and specular properties. The material is wrapped by a texture node that applies one layer to the material's diffuse color (baseColor) to create the land and oceans, a second layer applied to the material's specular factor to make the oceans shiny (a specular map), and a third layer applied to the material's emmisive factor to make shining city lights (an emission map).

````javascript
{

    nodes: [

        /*------------------------------------------------------------------
         * Texture with texture layers applied to base color and specularity
         *----------------------------------------------------------------*/
        {
            type: "texture",
            layers: [

                /*---------------------------------------------------------
                 * Underlying texture layer applied to the Earth material's
                 * baseColor to render the continents, oceans etc.
                 *--------------------------------------------------------*/
                {
                    uri: "images/earth.jpg",
                    applyTo:"baseColor"
                },

                /*---------------------------------------------------------
                 * Second texture layer applied to the Earth material's
                 * specular component to make the ocean shiney.
                 *--------------------------------------------------------*/
                {
                    uri: "images/earth-specular.gif",
                    applyTo:"specular"
                }
                ,

                /*---------------------------------------------------------
                 * Second texture layer applied to the Earth material's
                 * emission component to show lights on the dark side.
                 *--------------------------------------------------------*/
                {
                    uri: "images/earth-lights.gif",
                    applyTo:"emit"
                }
            ],

            /*---------------------------------------------------------
             * Sphere with some material
             *--------------------------------------------------------*/
            nodes: [

                {
                    type: "material",
                    specular: 5,
                    shine:100,
                    emit: 0.6,
                    baseColor: {r: 1, g: 1, b: 1},
                    nodes: [
                        {
                            type: "sphere"
                        }
                    ]
                }
            ]
        }
    ]
}
````

###Layer Blend Factor

We can specify an optional **blendFactor** on each texture layer to control the degree to which the layer contributes to the pixels already existing on the surface (ie. the material colour or effects of the previous texture layer).

This is useful for animating a fade from one texture to another.

The example below creates one layer that applies an image of Superman, followed by a second layer that applies General Zod. The second layer has a **blendFactor** of 0.4, causing it to blend 40% with the first layer:


[[image:textureBlend.jpg align##"center"]]

````javascript
 {
    type: "texture",

    id: "theTexture",

    layers: [
        {
            uri:"superman.jpg",
            //..
            applyTo:"baseColor",
            blendMode: "add",
            blendFactor: 1.0
        },
        {
            uri:"general-zod.jpg",
            //..
            applyTo:"baseColor",
            blendMode: "add",
            blendFactor: 0.4       // Fade in on top of superman layer
       }
    ]
}
````

Then we can animate the **blendFactor** of the second layer within [0.0..1.0] to animate the fade-in effect:

````javascript
var theTextNode = SceneJS.scene("theScene").findNode("theTexture");

var blendFactor = 0.7;  // Animate this per frame
theTextureNode.set("layers", {
    "1": {
        blendFactor: blendFactor
    }
});
````

##Bump Mapping

We can simulate a bumpy surface by applying a texture layer to the geometry's normal vectors. The R,G,B components of the texture image's pixels will store vectors by which the normals will be perturbed as the shader interpolates across the geometry's faces.

To show how it's done, we'll create the bumpy cube below. The checked pattern is done with one layer, which defines a colour map, while the bumps are done with a second layer that defines the bump map:

<span style##"display: block; text-align: center;">
</span><span style##"display: block; text-align: center;">[[image:bump-map.jpg]] [[image:normal_map.jpg]] [[image:pattern.jpg]]
</span>
<span style##"display: block; text-align: center;">**The bump mapped cube, along with the bump and color map images**</span>


Here's the implementation - note that we only specify attributes for the layers where we need to override the default values:

````javascript
{
    type: "material",
    baseColor:      { r: 1.0, g: 1.0, b: 1.0 },
    specularColor:  { r: 1.0, g: 1.0, b: 1.0 },
    specular:       0.9,
    shine:          6.0,

    nodes: [
        {
            type: "texture",

            /* A texture can have multiple layers, each applying an
             * image to a different material or geometry component.
             */

            /* Our first layer texture is the bump map, and is applied within
             * the fragment shader to our geometry node's normal vectors.
             */
            layers: [
                {
                    uri:"normal_map.jpg",
                    applyTo:"normals"
                }
                ,

                /* Our second texture layer is applied within the fragment
                 * shader to the baseColor of our material.
                 */
                {
                    uri:"pattern.jpg",
                    applyTo:"baseColor"
                }
            ],

            nodes: [
                {
                    type: "cube"
                }
            ]
        }
    ]
}
````

##Rendering while Loading

By default, a texture node renders it's child nodes while its layers are loading. We can override this behaviour with an optional **waitForLoad** flag (which is implicitly false by default). In the example below, we'll specify a texture that only renders its child [[cube]] once the texture has loaded.

````javascript
{
    type: "texture",

    waitForLoad: true,

    layers: [
        {
            uri:"normal_map.jpg",
            applyTo:"normals"
        }
    ],

    nodes: [
        {
           type: "cube"
        }
   ]
}
````
