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

#### Tidy up event management
See https://github.com/xeolabs/scenejs/issues/332