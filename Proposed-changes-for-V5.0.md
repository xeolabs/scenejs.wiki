SceneJS V5.0 will contain some API changes that will break backwards compatibility, along with a bunch of optimizations.

#### Arrays instead of vectors
Use arrays for node attributes such as positions and colors, instead of objects. Eg instead of 
````javascript 
{x:1, y:2, z:3}
```` 
we would have 
````javascript
[1,2,3]
````

#### Don't support batch setting of node attributes
Node attributes will no longer be settable like this:
````javascript
myRotate.set({ axis: [1,2,3], angle: 45 });
````
rather, they will always be set individually, eg:
````javascript
myRotate.setAxis([1,2,3]); 
myRotate.setAngle(45);
````
This will remove the nasty [prototype modification code](https://github.com/xeolabs/scenejs/blob/master/src/core/scene/node.js#L1205) mentioned in https://github.com/xeolabs/scenejs/issues/432

#### Tidy up event management
See https://github.com/xeolabs/scenejs/issues/332