To control the order in which parts of our scene render, we can wrap them in **layer** nodes:

````javascript
{
    type: "node",
    nodes: [
        {
            type: "layer",
            priority: 0,
            
            nodes: [
                {
                    type: "cube"
                }
            ]
        },
        {
            type: "layer",
            priority: 1,
            
            nodes: [
                {
                    type: "sphere"
                }
            ]
        },
        {
            type: "layer",
            priority: 2,
            
            nodes: [
                {
                    type: "teapot"
                }
            ]
        }
    ]
}
````

Now the [[cube]] will render first, followed by the [[sphere]], then the [[teapot]]. 

The layer nodes work by organising their subtrees into bins, sorted in ascending order by their **priority** attribute. Anything not within a layer node is in an implicit layer of priority 0.

Layers are useful for correct alpha blending, in which we need to order the rendering of transparent layers back-to-front so that they blend nicely.

## Performance

* Layers can negatively impact performance - by partitioning the draw list into bins, they counteract SceneJS state sorting