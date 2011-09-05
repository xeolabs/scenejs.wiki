The **scene** node defines the root of a scene graph, as shown in the example below.

See how we specify the ID of a WebGL canvas to bind our scene to, along with an optional ID of a DIV element for it to write logging output to. If we omit that ID, our scene will log to the console instead.

What is actually written to the log will be determined by the logging configurations for various SceneJS systems.

##Creating a Scene 

````javascript
SceneJS.createScene({

    id: "my-scene",		// Scene ID

    canvasId: "theCanvas",	// Bind to canvas

    contextAttr: {  		// Optional - attributes to pass to WebGL context
          //...
    },

    nodes: [

        // ... scene nodes ...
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

##Starting a Scene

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

##Pausing a Scene

Pausing a scene will stop it from rendering. Any updates made on the scene while paused will be buffered until it is next unpaused. The `idleFunc` and `sleepFunc` callbacks will not be called while paused.

````javascript
myScene.pause(true);
````

Unpausing will render a new frame reflecting any updates that were made while the scene was paused. 

````javascript
myScene.pause(false);
````

##Stopping a Scene

When we want to stop the scene:

````javascript
myScene.stop();
````