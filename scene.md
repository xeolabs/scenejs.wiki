The **scene** node is a [[node]] subtype which defines the root of a scene graph, as shown in the example below.

See also: [[Picking]]

##Creating a Scene 

Define a scene as shown below, specifying the scene ID, plus the ID of a WebGL canvas to bind it to. You can also create some scene nodes at the same time, or attach them later. We'll just create a [[lookAt]] to start with:

````javascript
SceneJS.createScene({

    id: "my-scene",		// Scene ID

    canvasId: "theCanvas",	// Bind to canvas

    contextAttr: {  		// Optional - attributes to pass to WebGL context
          //...
    },

    nodes: [
        
        // Define scene nodes here, or attach them later
 
        {
            type: "lookAt",
            id: "my-lookat",

            eye: { z: 100 },
            look: { z: 0 },

            nodes: [

                // ... more scene nodes ...
            ]
    ]
});
````

###contextAttr 

SceneJS allows us to optionally specify in **contextAttr** any attributes that we want it pass into the HTML canvas' getContext. Internally, SceneJS calls getContext on the HTML canvas in order to acquire a WebGL context our scene.

The attributes available are described in the [WebGL Specification](http://www.khronos.org/registry/webgl/specs/latest/).

##Selecting a Scene

````javascript
var myScene = SceneJS.scene("my-scene");
````
##Controlling Scene Execution
###Starting

Now we can start our scene's render loop, specifying

* `idleFunc` - optional callback to invoke in the idle period before each frame is rendered,
* `sleepFunc`- optional callback to invoke when the scene settles to sleep again after rendering all updates

````javascript
myScene.start({

    idleFunc: function() {	// Called continuously, within each interval
        // ...
    },

    sleepFunc: function() {    	// Called when all updates have been rendered
    }
});
````

###Pausing

Pausing a scene will stop it from rendering. Any updates made on the scene while paused will be buffered until it is next unpaused. The `idleFunc` and `sleepFunc` callbacks will not be called while paused.

````javascript
myScene.pause(true);
````

Unpausing will render a new frame reflecting any updates that were made while the scene was paused. 

````javascript
myScene.pause(false);
````

###Stopping

When we want to stop the scene:

````javascript
myScene.stop();
````

###Rendering one frame

The ````start```` method is the efficient and recommended way to set up a rendering loop, however if for some reason you want to render each frame explicitly you can use the ````renderFrame```` method.

The first usage will request that SceneJS process any pending scene updates then render a frame if any updates were processed, returning ````true```` if a frame was rendered:

````javascript
var wasRendered = SceneJS.scene("my-scene").renderFrame() 
````

The second usage will force a new frame regardless of whether updates were processed or not, and will always return ````true````:

````javascript
// Always returns true:
SceneJS.scene("my-scene").renderFrame({ force: true }) 
````

## Finding Nodes
Let's find that [[lookAt]] we created on our scene definition:

````javascript
var myLookatNode = myScene.findNode("my-lookat");
````

