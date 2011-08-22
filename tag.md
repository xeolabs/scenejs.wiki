The **tag** node allows us to apply regular expressions to mask which subgraphs are rendered. 

In this example we'll wrap a cube, sphere and teapot in tag nodes that each have some user-defined tag string:

````javascript
{
    type: "node",
    nodes: [
        {
            type: "tag",
            tag: "cubes",
            
            nodes: [
                {
                    type: "cube"
                }
            ]
        },
        {
            type: "tag",
            tag: "spheres",
            
            nodes: [
                {
                    type: "spheres"
                }
            ]
        },
        {
            type: "tag",
            tag: "teapots",
            
            nodes: [
                {
                    type: "teapots"
                }
            ]
        }
    ]
}
````

Then at any time we can specify a regular expression to select the which subset of those three objects are rendered. In this example we'll select just the cube and teapot:

````javascript
myScene.set("tagMask", "(cubes|teapots)");
````
The tagMask can also be an attribute of the root [[scene]] object:

````javascript
{
    type: "scene",
    id: "myScene",
    tagMask: "(cubes|teapots)",
    nodes: [ 
         //...
    ]
}
````

## Performance

* Keep the tag strings short to minimise expression matching overhead
* Optimise your expressions
* Beware possible performance impact of specifying a new expression every frame 