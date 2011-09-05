The `node` type is the base class for all scene node types, providing: 

 * [node identity](Node Identity)
 * [node connectivity](Node Connectivity)
 * [node iteration](Node Iteration)
 * getters/setters for attributes of `node` or its subclasses 
 * tagging with user-defined [node data](Node---Data)
 * access to [node cores](Node Cores) 
 
## Node Subtypes

* [[camera]]
* [[geometry]]
* [[imageBuf]]
* [[layer]]
* [[library]]
* [[light]]
* [[lookAt]]
* [material](Material)
* [[matrix]]
* [[morphGeometry]]
* [[quaternion]]
* [[rotate]]
* [[scale]]
* [[scene]]
* [[tag]]
* [teapot](Teapot)
* [[texture]]
* [[translate]]

### Get node type

````javascript
var type = myLookat.get("type");  // Will be "lookAt"
````
