The `node` type is the base class for all scene node types, providing identity, connectivity and generic accessor methods. The `node` type can be instantiated directly to create a scene branch node.

See also:

 * the [[scene]] node
 * [node identity](Node Identity)
 * [node connectivity](Node Connectivity)
 * [node iteration](Node Iteration)
 * tagging with user-defined [node data](Node---Data)
 * access to [node cores](Node Cores) 
 
## Attribute accessor methods
The `node` type provides accessor methods through which attributes and adjacent nodes may be created, queried or destroyed on the `node`, where applicable:

* `add` to attach child nodes and addable attributes, 
* `inc' to increment incremental attributes,
* `dec` to decrement decremental attributes,
* `insert` to insert child nodes and insertable attributes, 
* `remove` to remove child nodes and removeable attributes, 
* `get` to query adjacent nodes and readable attributes,
* `set` to update writeable attributes.

Each of these methods will generally take a key and value. The key will correspond with the key used in JSON representations.

For example, if we define a [[rotate]] and [[scale]] like this:
 
````javascript
myRotate = myScene.add(
    "node", 
    { 
        type: "rotate",
        id: "my-rotate",
        angle: 45,
        y: 1.0,

        //...
        nodes: [
            {
                type: "scale",
                id: "my-scale",
                x: 2.0,

                //...
            }
        ]
    });
````
then we can access the `rotate`'s attributes like this:

````javascript
var type = myRotate.get("type");  // Will be "rotate"
var id = myRotate.get("id");  // Will be "my-rotate"
var angle = myRotate.get("angle");

myRotate.set("angle", 35);

var myScale = myRotate.get("node", 0);

//...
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


