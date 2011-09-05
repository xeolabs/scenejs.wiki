The `node` type is the base class for all scene node types, providing: 

 * node ID
 * scene connectivity
 * getters/setters for attributes of `node` or its subclasses 
 * tagging with user-defined data
 * access to node cores 
 
## Finding a node in a [[scene]]
Example - finding a [[lookAt]]:

````javascript
var myScene = SceneJS.scene("my-scene");
var myLookatNode = myScene.findNode("my-lookat");
````
## 

## Getting/setting ID

````javascript
var id = myLookatNode.get("id");

myLookatNode.set("id", "my-lookat-renamed");
````

## Adding a child node

Let's add a [[camera]] node to our [[lookAt]]. See how we can define further child nodes of the [[camera]] while we're at it:
````javascript
myLookatNode.add(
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

## Getting a child node
````javascript
var myCamera = myLookatNode.get("my-camera");

````

