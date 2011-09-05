In this page: **connecting and traversing nodes**

The [[node]] base type allows us to connect all node types into parent-child relationships as shown below. 

SceneJS does not enforce constraints on what types may be connected to each other. You may however get unexpected results if you connect a [[lookAt]] node as child of a [[texture]], for example. 

See also:
 
 * [node iteration](Node Iteration)

### Add child node
Let's add a [[camera]] node to our [[lookAt]]. See how we can define further child nodes of the [[camera]] while we're at it:

````javascript
myLookat.add(
    "node", 
    { 
       type: "camera",
       id: "my-camera",
       {
            optics: {
                type   : "perspective",
                fovy   : 60.0,           // Horizontal field of view in degrees
                aspect : 1.0,            // Aspect ratio of the field of view
                near   : 0.10,           // Distance of the near clipping plane
                far    : 10000.0         // Distance of the far clipping plane
            },
            nodes: [
                 // ... optional child nodes
            ]
       } 
    });
````

### Add many child nodes
````javascript
myLookat.add(
    "nodes", 
    [
        { 
           type: "camera",
           id: "my-camera",
           // ....
        },

       //... more nodes ...
    ]    
});
````


### Insert a node above child nodes

````javascript
myNode.insert("node", {
                 type: "rotate",
                 id: "my-rotate",
                 x: 1.0,
                 angle: 45
             });
````

### Get child nodes

Get child by ID:

````javascript
var myCamera = myLookatNode.node("my-camera");
````

Get child by index:

````javascript
var myCamera = myLookatNode.node(0);
````

### Get parent node

````javascript
myLookat = myCamera.parent();
````

### Remove child nodes

Remove child by ID:

````javascript
myLookat.remove("node", "my-camera");
````

Remove child by index:

````javascript
myLookat.remove("nodeAt", 0);
````

