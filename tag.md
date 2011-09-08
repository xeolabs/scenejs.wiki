**ALPHA STATUS FEATURE**

The **tag** node is a [[node]] subtype that attaches a name to its subtree for the purpose of render masking. 

Wrap your subgraphs in **tag** nodes when you want to be able to selectively render them:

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
                    type: "sphere"
                }
            ]
        },
        {
            type: "tag",
            tag: "teapots",
            
            nodes: [
                {
                    type: "teapot"
                }
            ]
        }
    ]
}
````

Then at any time we can specify a regular expression to select which subset of those three objects are rendered. In this example we'll select just the cube and teapot:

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

## Notes

* Child tags override parent tags
* Keep tag strings short to minimise expression matching overhead
* Optimise your expressions
* Beware the performance impact of setting a complex **tagMask** for each frame