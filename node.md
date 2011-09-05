The `node` type is the base class for all scene node types, providing: 

 * node identity
 * [node connectivity](Node Connectivity)
 * [node iteration](Node Iteration)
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

