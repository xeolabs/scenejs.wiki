The [[node]] type provides accessor methods through which attributes and adjacent nodes may be created, queried or destroyed on the `node`, where applicable:

* `add` to attach child nodes and addable attributes, 
* `get` to query adjacent nodes and readable attributes,
* `set` to update writeable attributes.
* `inc' to increment incremental attributes,
* `dec` to decrement decremental attributes,
* `insert` to insert child nodes and insertable attributes, 
* `remove` to remove child nodes and removeable attributes, 

Each of these methods will generally take a key and value, where the key will correspond with the key used in JSON representations.

## add

Adding a subtree containing a [[rotate]] and [[scale]] to a [[scene]]:
 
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

See [[Node Connectivity]]

## get

Getting the [[rotate]] node's child nodes and attributes:

````javascript
var type = myRotate.get("type");  // Will be "rotate"
var id = myRotate.get("id");  // Will be "my-rotate"
var angle = myRotate.get("angle");
var myScale = myRotate.get("node", 0);

//...
````

## set

Setting the [[rotate]] node's `angle` attribute:

````javascript
myRotate.set("angle", 35);
````

Setting multiple attributes on the [[rotate]] node:

````javascript
myRotate.set({
    angle: 75,
    x: 0.0,
    z: 1.0
});
````

## inc 

Incrementing the [[rotate]] node's `angle` attribute by 5 degrees:

````javascript
myRotate.inc("angle", 5);
````

## dec 

Decrementing the [[rotate]] node's `angle` attribute by 5 degrees:

````javascript
myRotate.dec("angle", 5);
````

## insert

Insert a node above child nodes:

````javascript
myRotate.insert(
    "node", {
         type: "rotate",
         id: "my-other-rotate",
         y: 1.0,
         angle: 45
 });
````

See [[Node Connectivity]]

## insert

Remove the [[scale]] from the [rotate]]:

````javascript
myRotate.remove("node", "my-scale");
````

See [[Node Connectivity]]