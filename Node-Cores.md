Enables state sharing among scene nodes for efficient execution and memory use
## Concept
Traditionally, reuse within a scene graph is done by attaching [[node]]s to multiple parents, which can have a  performance impact when the engine must process multiple parent paths.

SceneJS takes an alternative approach with "node cores", a [concept borrowed from OpenSG](http://www.opensg.org/htdocs/doc-1.8/PageSystemNodesNCores.html) in which we may define a [[node]] as having a named "state core" that may be shared by other nodes of the same type. 

This has the added bonus that updates to any [[node]] will immediately take effect on other [[node]]s that share the same core, which helps realise the SceneJS philosophy that JavaScript execution paths be as short as possible.

So a SceneJS node has two parts:

- generic [[node]] information such as scene connectivity, identity etc, and
- attributes specific to the [[node]]'s subtype - ie. the shareable core

Node cores replace the **instance** node that exists in earlier versions of SceneJS.

##Example

In this example we define a [[geometry]] and a [[material]] within a [[library]], assigning our own core IDs to those nodes. Then further down we define a section of scene that has a [[geometry]] and a [[material]] that reuse the cores defined by those nodes. Recall that a library node simply prevents its sub-nodes from being independently traversed into. We just use one here to help illustrate how cores can be used to implement content reuse within a scene graph.

````javascript
{
    type: "library",  // Prevents traversal into children
    nodes: [

        {
            type: "geometry",
            coreId : "my-geometry-core",
            positions: [..],
            normals: [.,],
            indices: [..],
            primitive: "triangles"
        },
        {
            type: "material",
            coreId : "my-material-core",
            baseColor: { r: 1.0 }
        }
   ]
},
{
   type: "rotate",
   id: "my-rotate",
   angle: 30,
   y: 1.0,

   nodes: [
      {
         type: "material",
         id: "my-material",
         coreId: "my-material-core",
         nodes: [
            {
               type: "geometry",
               coreId: "my-geometry-core"
            }
         ]
      }
   ]
}
````

Now we can query the ID of the the nodes' cores like this:

````javascript
var scene = SceneJS.scene("my-scene"); // Suppose this is our sceneId
var materialCoreId = scene.findNode("my-material").get("coreId");
var rotateCoreId = scene.findNode("my-rotate").get("coreId");
````

Since we did not specify a core ID for the [[rotate]] node, it will have created its own core instead of attempting to find one on some other rotate node. The core ID will therefore be a randomly generated UUID.

##Updating Cores

Modifications to a core will instantly (ie. efficiently) apply to all nodes that use the core. For example, if we update the baseColor on the "my-material" node then any other [[material]] using the same core will instantly receive the same baseColor:

````javascript
scene.findNode("my-material").set("baseColor", { r: 1.0, g: 0.5 });
````

## Non-coreable nodes in V2.0
All node types will be shareable eventually. Until then, the non-shareable nodes types are:

* [[rotate]]
* [[scale]]
* [[translate]]
* [[quaternion]]
* [[matrix]]
* [[clip]]
* [[billboard]]

This still leaves enough shareable types to support libraries of things like effects and geometries.