A **scale** node is a [[node]] subtype that defines a translation transform that is applied to nodes in its subtree.

This example defines scale offsets for X, Y and Z axis:

````javascript
{
    type: "scale",

    id: "my-scale",

    x: 0.5,
    y: 2.0,
    z: 0.0,    // Default is 0.0

    nodes: [
       // .... sub-nodes ...
    ]
}
````

Now to interact with our scale node (assumes our scene has ID "my-scene"):

````javascript
// Select the node:
var myScale = SceneJS.scene("my-scene").findNode("my-scale");

// Set the X-axis offset:
myScale.set("x", 1.5);

// Another way to set the offsets:
myScale.set("xyz", { x: 0.5, z: 3.2 });

// Increment some offsets:
myScale.inc({ x: 0.1, z: 0.2 });

// Multiply some offsets:
myScale.mul({ x: 2.0, y: 2.0 });

// Get all offsets:
var xyz = myScale.get("xyz");
var x = xyz.x;

// Get one offset:
var x = myScale.get("x");
````
