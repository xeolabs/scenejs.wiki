### Iteration over a subtree

The [[node]] base type defines an `eachNode` method with which we may iterate over the [[node]]s in its subtree.

**Options**

 * `andSelf` - include selected node in iteration
 * `depthFirst` - depth-first iteration of all sub-nodes
 * `breadthFirst` - breadth-first iteration of all sub-nodes

If neither `depthFirst` nor `breadthFirst` are selected then only the immediate children of the target node are visited.

The following example iterates depth-first over all sub-nodes of a given scene node, changing the `baseColor` attribute of each [[material]] encountered:

````javascript
var myNode = myScene.findNode("my-node");

myNode.eachNode(
    function() {
        if (this.get("type") == "material") {
            this.set({ baseColor: { r: 1, g: 0, b: 0}});
        }
    },
    {
        andSelf: true,     // Visit our myLookat node as well
        depthFirst: true   // Descend depth-first into tree
    }
);
````

### Iterate over parent nodes

The [[node]] base type also defines an `eachParent` method with which we may iterate over [[node]]s on path up to the [[scene]] at the root

````javascript
myNode.eachParent(
    function() {
        alert("At parent node: " + this.get("ID"));
    }
);
````