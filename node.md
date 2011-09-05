The `node` type is the base class for all scene node types, providing: 

 * node ID
 * scene connectivity
 * getters/setters for attributes of `node` or its subclasses 
 * tagging with user-defined data
 * access to node cores 
 
## Find a node in a scene
````javascript
var myScene = SceneJS.scene("my-scene");
var myLookat = myScene.findNode("my-lookat");
````
## 

## Get and set node ID
````javascript
var id = myLookat.get("id");
myLookat.set("id", "my-lookat-renamed");
````

## Add a child node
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

### Add multiple child nodes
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

## Get a child node
### Get by ID
````javascript
var myCamera = myLookatNode.node("my-camera");
````

### Get by index
````javascript
var myCamera = myLookatNode.node(0);
````

