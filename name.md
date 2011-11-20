The **name** node is a subtype of [[node]] that makes its subtree pickable. When we pick any [[geometry]] nodes in its subtree we will in effect pick the **name** node.

````javascript
{
    type: "node",
    nodes: [
        {
            type: "name",
            id: "my-cube",
            
            nodes: [
                {
                    type: "cube"
                }
            ]
        },
        {
            type: "name",
            id: "my-sphere",
            
            nodes: [
                {
                    type: "sphere"
                }
            ]
        },
        {
            type: "name",
            id: "my-teapot",
            
            nodes: [
                {
                    type: "teapot"
                }
            ]
        }
    ]
}
````

### Picking
Then we can do a pick on our scene to find the **name** that contains [[geometry]] that intersects the mouse position:

````javascript
var hit = scene.pick(45, 150); // Picking at canvas coordinates

if (hit) {
    alert("Picked 'name' node(s) with name '" + hit.name + 
             "' at canvas coords " + hit.canvasPos[0] + ", " + hit.canvasPos[1]);
} else {
    alert("Nothing picked");
}
````

### Ray Picking
When we pass a ````rayPick```` option we will also obtain the world-space coordinates at which a ray cast from the eye position intersects with whatever [[geometry]] is picked:

````javascript
var hit = scene.pick(45, 150, { rayPick: true });  // Picking at canvas coordinates

if (hit) {
    alert("Picked 'name' node(s) with name '" + hit.name + 
             "' at canvas coords " + hit.canvasPos[0] + ", " + hit.canvasPos[1]
             "' and world coords " + hit.worldPos[0] + ", " + hit.worldPos[1] + ", " + hit.worldPos[2]);
} else {
    alert("Nothing picked");
}
````
## Notes

* The pick result contains the **name** attribute of the picked ````name```` node (or nodes). This allows multiple ````name```` nodes to have the same name.
* Child names override parent names
* Picking is optimised for things like mouseover; the pickbuffer is retained and remains bound as long as a new frame is not rendered