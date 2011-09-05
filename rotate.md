A **rotate** node is a [[node]] subtype that defines a rotation transform that is applied to nodes in its subgraph.

This example defines a rotation of 45 degrees about the Y-axis:

````javascript
{
    type: "rotate",
    id: "my-rotate",

    angle: 45.0,
    x: 0,
    y: 1,
    z: 0,

    nodes: [
       // .... sub-nodes ...
    ]
}
````

Now lets get and set various attributes of our rotate node.

````javascript
// First, we'll select the node (assuming our scene has ID "my-scene"):
var myRotate = SceneJS.scene("my-scene").findNode("my-rotate");

// Now set the rotation angle:
myRotate.set("angle", 55);

// Increment the rotation angle:
myRotate.inc("angle", 5);

// Multiply the rotation angle:
myRotate.mul("angle", 1.5);

// Get rotation angle:
var angle = myRotate.get("angle");

// Set the rotation axis:
myRotate.set({ x: 1, Y: 0);

// Another way to set the axis:
myRotate.set("xyz", { x: 0, z: 1 });

// Get the rotation axis:
var xyz = myRotate.get("xyz");
var x = xyz.x;

// Get one component of the rotation axis:
var x = myRotate.get("x");
````
