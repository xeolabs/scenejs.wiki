The **morphGeometry** node is a [[node]] subtype that defines keyframes to interpolate the positions, normals, and UV cordinates of [[geometry]] nodes in its subtree.

The example below morphs a [[geometry]]'s positions and normals. We'll not define those arrays on the [[geometry]] itself because the `morphGeometry` will supply them, but we will provide UV coordinates on the [[geometry]] since those are not being morphed.

````javascript
{
    type: "morphGeometry",
    id: "my-morph",

    /* Start at first target
     */
    factor: 0.0,

    /* Seconds at each target
     */
    keys: [ 0.0, 1.0 ];

    /* Minimum of two morph targets required
     */
    targets: [

        /* Target 1
         */
        {
            positions: [ 5, 5, 0, -5, 5, 0, -5,-5, 0,  5,-5, 0 ],
            normals : [-1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0 ]
        },

        /* Target 2
         */
        {
            positions: [ 0, 5,  5, 0, 5, -5, 0,-5, -5, 0, -5, 5 ],
            normals : [ 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1 ]
        }
    ],

    nodes:[

        /* We can have as many geometry nodes as we want inside our morphGeometry
         */

        {
            type: "geometry",

            primitive: "triangles",

            indices : [ 0, 1, 2, 0, 2, 3 ],
            uv      : [1, 1, 0, 1, 0, 0,1, 0]
        }
    ]
}
````
Now to drive our morph to half way between targets, we set it's interpolation factor, which is a value within the range of the morph's `keys`:

````javascript
myScene.findNode("my-morph").set("factor", 0.5);
````
##Customised Loading
You'll probably want to load your morph data from some secret and compressed custom format. Do that by plugging in a custom implementation of the [[MorphGeoLoader]] service, then configure your `morphGeometry' to load through a stream provided by that service:

````javascript
{
     type: "morphGeometry",
     stream: "my-stream"
}
````