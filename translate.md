A **translate** node is a [[node]] subtype that defines a translation transform that is applied to nodes in its subtree.

This example defines translate offsets for X, Y and Z axis:

````javascript
{
    type: "translate",

    id: "my-translate",

    x: 0.5,
    y: 2.0,
    z: 0.0,    // Default is 0.0

    nodes: [
       // .... sub-nodes ...
    ]
}
````

Now to interact with our translate node (assumes our scene has ID "my-scene"):

````javascript
// Select the node:
var myTranslate = SceneJS.scene("my-scene").findNode("my-translate");

// Set the X-axis offset:
myTranslate.set("x", 1.5);

// Another way to set the offsets:
myTranslate.set("xyz", { x: 0.5, z: 3.2 });

// Increment some offsets:
myTranslate.inc({ x: 0.1, z: 0.2 });

// Multiply some offsets:
myTranslate.mul({ x: 2.0, y: 2.0 });

// Get all offsets:
var xyz = myTranslate.get("xyz");
var x = xyz.x;

// Get one offset:
var x = myTranslate.get("x");
````
