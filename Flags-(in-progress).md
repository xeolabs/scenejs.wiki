The **flags** node is a [[node]] subtype that enables or disables the effect of selected node types in its subtree.

The example below demonstrates the flags attribute in action. All the available flags are specified, set here to default values - you only actually need to specify them when you want to override the default values.

* **enabled** - enables traversal of the subtree. When this is false, the node will not be rendered.
* **fog** - enables effect of [[fog]] nodes to be applied to the subtree.
* **colortrans** - enables effect of [[colortrans]] nodes on subtree. [deprecated, use custom shader node]
* **clipping** - enables effect of [[clip]] nodes on the subtree.
* **picking** - enables [[geometry]] nodes in the subtree to be [[SceneJS.withNode - pick|picked]]. When this is false, then picking geometry nodes among the nodes will have no effect.
* **visible** - enables drawing of [[geometry]] nodes within the subtree. When this is false, the geometry's will not be drawn, however the subnodes will be processed during traversal to allow them to allocate buffers, load textures etc.
* **transparent** - when this is true, [[geometry]] nodes will appear transparent when they have [[material]] nodes with alpha values less than 1.0. So this flag is to indicate that such alpha values specify transparency.
* **specular** - when this is false, specular highlights as defined for [[geometry]] nodes by [[light]] and [[material]] nodes, will be disabled.
* **backfaces** - show backfaces when true
* **frontface** - specify vertex winding for frontfaces - "cw" or "ccw" for clockwise or counter-clockwise, respectively

````javascript
{
    type: "node",

    nodes: [
        {
            type: "flags",
            id: "my-node",

            flags: {
                enabled : true,     // Node not culled from traversal
                fog: true,          // Fog enabled
                colortrans : true,  // Effect of colortrans enabled [deprecated, use custom shader node]
                clipping : true,    // User-defined clipping enabled
                picking : true,     // Picking enabled
                visible : true,     // Node visible
                transparent: false,
                specular: true,      // Specular highlights enabled on geometry
                backfaces: true,     // Do not cull backfaces
                frontface: "cw"      // Front faces have counter-clockwise vertex winding
                                     //   (only relevant when backfaces is false)
            },

            nodes: [

                // ... sub nodes ...
            ]
        }
    ]
}
````

To modify our flags:

````javascript
var myNode = SceneJS.withNode("my-node");

// Sets the value of the "clipping" flag, leaving other flags untouched:
myNode.set("flags", { clipping: false });

var flags = myNode.get("flags");
var clipping = flags.clipping;
````

Flags may be nested. In the next example, we'll define an outer [[material]] node that defines an alpha value less than one. Within that, we'll have a [[node]] with flags that enable transparency (enabling the alpha to specify the degree of transparency) and disables picking. Then within that we'll have a couple of [[teapot|teapots]], each with flags. The first teapot's flags override transparent and picking to make it opaque and pickable. The second teapot's flags override picking and inherit transparency, making it pickable and transparent.

````javascript
{

    type: "material",
    alpha: 0.5,

    nodes: [
        {
            type: "flags",
            flags: {
                picking : false,
                transparent: true,
            },

            nodes: [

                /* First teapot - opaque and pickable
                 */

                {
                    type: "flags",
                    flags: {
                        picking : true,
                        transparent: false
                    },
                    nodes: [{type: "teapot"}]
                },

                /* Second teapot - transparent and pickable
                 */

                {
                    type: "flags",
                    flags: {
                        picking : true,
                        transparent: false
                    }
                    nodes: [{type: "teapot",x: 10 0}]
                }
            ]
        }
    ]
 }
````