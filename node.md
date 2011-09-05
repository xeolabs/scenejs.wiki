The `node` type is the base class for all scene node types, providing the following functionality which we'll document on other pages: 

 * [node identity](Node Identity)
 * [node connectivity](Node Connectivity)
 * [node iteration](Node Iteration)
 * tagging with user-defined [node data](Node---Data)
 * access to [node cores](Node Cores) 
 
The `node` type provides accessor methods through which attributes and adjacent nodes may be created, queried or destroyed on the `node`:

* `add` to attach child nodes and addable attributes, 
* `insert` to insert child nodes and insertable attributes, 
* `remove` to remove child nodes and removeable attributes, 
* `get` to query adjacent nodes and readable attributes,
* and `set` to update writeable attributes.

Each of these will generally take a key and value. The key will correspond with the key used in JSON representations.

For example, if we define a [[lookAt]] like so:
 
````javascript
myLookat = myScene.add(
    "node", 
    { 
        type: "lookAt",
        id: "my-lookat",
        //...
    });
````
then we can access the `type` and `id` attributes like this:

````javascript
var type = myLookat.get("type");  // Will be "lookAt"
var id = myLookat.get("id");  // Will be "my-lookAt"
````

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


