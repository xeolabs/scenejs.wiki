A [[node]] subtype which assigns its subtree to a prioritised render bin.

Wrap your subgraphs in `layer` nodes to make SceneJS render them in a particular order, as shown in the example below. The `layer` node are usually used for controlling the order in which objects are blended for transparency, such as in this [live example](http://scenejs.org/dist/v2.0.0/extr/examples/transparency-sorting-using-layers/index.html).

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

Now the [[cube]] will always render first, followed by the [[sphere]], then the [[teapot]]. 

The `layer` nodes work by organising their subtrees into bins, sorted in ascending order by their `priority` attribute. Anything not within a `layer` node is in an implicit layer of priority 0.

Layers are useful for correct alpha blending, in which we need to order the rendering of transparent objects back-to-front so that they blend nicely.

## Notes

* Child `layers` override parent `layers`
* Layers can negatively impact performance - by partitioning the draw list into bins, they counteract SceneJS state sorting
* The depth buffer will still cause nearer objects to overlap farther objects - `layers` are typically used to control _blending order_