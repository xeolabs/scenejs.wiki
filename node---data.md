We can annotate a [[node]] or any of its subtypes with a map of arbitrary data - this is useful for pinning application-layer semantics or state onto our scene graph:  

Define a node with data:

````javascript
someNode.add("node", {
    type: "rotate",
    id: "my-rotate",

    angle: 45,
    y: 1.0,
    
    data: {
        foo: "bar"
    }
});
````

Set data on a node:

````javascript
myRotate = myScene.findNode("my-rotate");

myRotate.data({
        name: "Cookie Monster",
        food: "cookies"
    });
````

Get data on a node:

````javascript

var theData = myRotate.data();

theData.food = "Cheezles";

myRotate.data(theData);
```

Get and set individual fields of data:

````javascript
var name = myRotate.data("name");
myRotate.data("name", "CheezleMonster");
````