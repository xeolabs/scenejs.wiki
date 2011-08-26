SceneJS allows us to create multiple scene graphs within the same JavaScript runtime environment, where the nodes within each scene can have the same IDs as nodes in the other scenes.

This makes it easy to create/update/destroy nodes across multiple scenes in parallel. For example, we could have a different view of a model in each scene, then to animate parts of the model we can "broadcast" updates to target nodes (eg. transform nodes) that share the same ID across the different scenes.

=Requirements= 
* Minimal disruption to the existing API and projects
* Multiple scenes, each in a different canvas
* One scene per canvas (might allow multiple scenes per canvas in future)
* Ability to duplicate the same node IDs across many scene graphs (without the nodes necessarily being the same type - just ID duplication)
* Ability to use the Message API to broadcast the same update to all nodes with a given ID within a selected set of scenes

###Creating a Scene
We create a [[scene]] using `SceneJS.createScene`, which allows us to define as much of the scene as we like in one call - just the scene root, or an entire scene graph.

* the root node can only be a [[scene]], so any `type` attribute we specify for that will be ignored.
* the ID of the scene root node must be globally unique
* the IDs of sub-nodes only need to be unique within the scene

````javascript
SceneJS.createScene({
    id:"my-scene",
    nodes: [
         // ..any sub nodes..
    ]
});
````

###Selecting a Scene

````javascript

var scene = mySceneJS.scene("my-scene");
````

###Adding a Node to a Scen

````javascript
scene.add("node", {
    type: "lookAt",
    id: "my-lookat",
    eye: { x: 0, y: 0, z: 100 },
    look: { x: 0, y: 0, z: 0 },
    nodes: [
        //...sub nodes...
    ]
});
````

###Selecting a Node within a Scene

````javascript
var lookat = scene.findNode("the-lookat")
````

###Adding a Child to a Node

With the target node selected, add a child to it using the regular **add** method:

````javascript
lookat.add("node", {
    type: "camera",
    id:"the-camera",
    nodes: [
       // ...
    ]
});
````

###Message API

When sending a message, we use a new in-built command, [[SceneJS.Message#selectScenes|selectScenes]], which can optionally select multiple scenes for when we want to broadcast updates to many scenes. Sub-messages of that will be broadcast to the selected scene(s). The advantage of using the selectScene command, rather than direct each sub-message at target scenes, is that the sub-message syntax does not need to be changed (where the commands would need each have one or more scene IDs).

````javascript
SceneJS.Message.send({
    command: "selectScenes",
    target: ["my-scene", "my-scene2"],
    messages:[
        {
            command: "update",
            target: "my-lookat",
            set: {
                eye: {
                    x: 100.0
                }
            }
        }
    ]
````