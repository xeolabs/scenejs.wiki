The `library` node is a [[node]] subtype which marks its subtree as a **library section**, causing traversal to bypass it. These are useful when we want certain nodes within our scene graph to define a library of [cores](https://github.com/xeolabs/scenejs/wiki/Node-Cores) for use by other nodes within other "live" sections of the graph.

The example below defines a [[geometry]] and a [[material]] within a [[library]], assigning **core IDs** to those nodes. Then further down we define a section of scene that has a [[geometry]] and a [[material]] that reference the cores. 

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

Modifications to the cores will instantly update the subscriber nodes. For example, if we update the baseColor on the "my-material" node then any other [[material]] using the same core will instantly receive the same baseColor:

````javascript
scene.findNode("my-material").set("baseColor", { r: 1.0, g: 0.5 });
````
