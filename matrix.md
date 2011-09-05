What is the **matrix**? In SceneJS, Mr Andersen, it's a [[node]] subtype that applies a model space transformation to its subtree.

See also: [[rotate]], [[scale]], [[translate]] and [[quaternion]]

Example - a cube translated along the X, Y and Z axis:

````javascript
{
    type: "matrix",
    elements : [  1, 0, 0, 10,
                  0, 1, 0, 5,
                  0, 0, 1, 3,
                  0, 0, 0, 1
         ],
      nodes: [{ type: "cube" }]
}
````
