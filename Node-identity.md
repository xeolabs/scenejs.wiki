The [[node]] base class provides an ID attribute by which the node may be uniquely identified within its [[scene]]. 

 * The ID only needs to be unique within its scene - we can therefore share the same JSON node definitions across many scenes.
* The ID is optional - when we create a node without an ID SceneJS will assign a random one.

### Create node with ID

````javascript
var myScene = SceneJS.scene("my-scene");
myScene.add(
    "node", 
    {
        type: "lookAt",
        id: "my-lookat",
        
        // ...
    }); 
````

### Find a node by ID

````javascript
var myLookat = myScene.findNode("my-lookat");
````

### Get and set node ID

````javascript
var id = myLookat.get("id");
myLookat.set("id", "my-lookat-renamed");
````

### Create node in two scenes

````javascript
var nodeJSON = {
        type: "lookAt",
        id: "my-lookat",
        
        // ...
};

var myScene = SceneJS.scene("my-scene");
myScene.add("node", nodeJSON); 

var myOtherScene = SceneJS.scene("my-other-scene");
myOtherScene.add("node", nodeJSON); 
````

