The `node` type is the base class for all scene node types, providing: 

 * node identity
 * scene connectivity
 * node iteration
 * getters/setters for attributes of `node` or its subclasses 
 * tagging with user-defined [node data](node---data)
 * access to [node cores](Node Cores) 
 
## Node Identity
### Find a node by ID

````javascript
var myScene = SceneJS.scene("my-scene");
var myLookat = myScene.findNode("my-lookat");
````

### Get and set node ID

````javascript
var id = myLookat.get("id");
myLookat.set("id", "my-lookat-renamed");
````

### Get node type

````javascript
var type = myLookat.get("type");  // Will be "lookAt"
````

## Scene Connectivity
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

### Get child nodes

Get child by ID:

````javascript
var myCamera = myLookatNode.node("my-camera");
````

Get child by index:

````javascript
var myCamera = myLookatNode.node(0);
````

### Remove child nodes

Remove child by ID:

````javascript
myLookatNode.remove("node", "my-camera");
````

Remove child by index:

````javascript
myLookatNode.remove("nodeAt", 0);
````

## Node Iteration
###Iterate over child nodes

**Options**

 * `andSelf` - include selected node in iteration
 * `depthFirst` - depth-first iteration of all sub-nodes
 * `breadthFirst` - breadth-first iteration of all sub-nodes

If neither `depthFirst` nor `breadthFirst` are selected then only the immediate children of the target node are visited.

The following example iterates depth-first over all sub-nodes of our [[lookAt]] node, changing the `baseColor` attribute of each [[material]] encountered:

````javascript
myLookat.eachNode(
    function() {
        if (this.get("type") == "material") {
            this.set({ baseColor: { r: 1, g: 0, b: 0}});
        }
    },
    {
        andSelf: true,     // Visit our myLookat node as well
        depthFirst: true   // Descend depth-first into tree
    }
);
````

### Iterate over parent nodes
Visit each parent on path to [[scene]] at root:

````javascript
myCamera.eachParent(
    function() {
        alert("At parent node: " + this.get("ID"));
    }
);
````
