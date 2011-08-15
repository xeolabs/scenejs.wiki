The material nodes defines how light is reflected by the [[geometry]] within their subgraphs. These may be defined anywhere within our scene graphs, and may be nested. When nested, the inner material nodes will completely override those on outer material nodes. They may be defined either above or below [[lights]] nodes, which provide the light for the geometry to reflect.

When we do not specify material nodes, SceneJS provides an implicit material with the following attributes:
|| **baseColor** || { r: 0.0, g: 0.0, b: 0.0 } ||
|| **specularColor** || { r: 0.0, g: 0.0, b: 0.0 } ||
|| **specular** || 1 ||
|| **shine** || 10 ||
|| **alpha** || 1.0 ||
|| **emit** || 0.0 ||
Then on our material nodes, as with all node types, we need only specify only the attributes we want to override.

##Usage Example

The following example defines a sphere [[geometry]], wrapped with a directional [[light]] source and a material that specifies how the geometry reflects the light components.

````javascript
{
    type: "light",
    mode: "dir",
    color: { r: 1.0, g: 1.0, b: 0.0 },
    diffuse: true,
    specular: true,
    dir: { x: 1.0, y: 2.0, z: 0.0 }, // Direction of light from coordinate space origin

    nodes: [
        {
            type: "material",
            baseColor:      { r: 0.9, g: 0.2, b: 0.2 },  // Default is { r: 0, g: 0, b: 0 }
            specularColor:  { r: 0.9, g: 0.9, b: 0.2 },  // Default is { r: 0, g: 0, g: 0 }
            emit:           0.0,                         // Default is 0
            specular:       0.9,                         // Default is 1
            shine:          6.0                          // Default is 10

            nodes: [
                {
                    type: "sphere"
                }
            ]
        }
    ]
}
````

##Alpha Transparency

Now lets make the sphere transparent. In the example below, we'll add an 'alpha' attribute to the material, along with a 'transparent' [[node - Flags|flag]] on the light node to specify that the alpha value is a degree of transparency.
* An alpha value of 1.0 is opaque, a value of 0.0 is transparent.
* We could put that flag on any node on the path from the geometry to the root, including the geometry.

When we have multiple transparent objects, it may be a good idea to use [[node - layer#x-Ordered Selection of Layers-Transparency with Layers|transparency with layers]] to control the order in which they blend.

````javascript
{
    type: "light",
    mode: "dir",
    color: { r: 1.0, g: 1.0, b: 0.0 },
    diffuse: true,
    specular: true,
    dir: { x: 1.0, y: 2.0, z: 0.0 }, // Direction of light from coordinate space origin

    nodes: [        

        /* Enable transparency with a "transparent" flag
         */
        {
            type: "flags",
            flags: {
                transparent: true
            },
            nodes: [
                {
                    type: "material",
                    baseColor:      { r: 0.9, g: 0.2, b: 0.2 },
                    specularColor:  { r: 0.9, g: 0.9, b: 0.2 },
                    emit:           0.0,
                    specular:       0.9,
                    shine:          6.0,

                    /* Combined with the 'transparent' flag on the super-node,
                     * this alpha value specifies 50% transparency
                     */
                    alpha: 0.5,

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