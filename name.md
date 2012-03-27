The ````name```` node is a subtype of [[node]] that makes its subtree pickable. Picking any [[geometry]] nodes in its subtree will obtain the name value of the ````name```` node that wraps it. We also have the option to obtain the world-space ray intersection as well.

As shown in the snippet below, multiple ````name```` nodes can have the same name values:

````javascript
{
    type: "node",
    nodes: [
        {
            type: "name",
            name: "my-cube",
            
            nodes: [
                {
                    type: "cube"
                }
            ]
        },
        {
            type: "name",
            name: "my-spheres",
            
            nodes: [
                {
                    type: "sphere"
                }
            ]
        },
        {
            type: "name",
            name: "my-spheres",
            
            nodes: [
                {
                    type: "sphere"
                }
            ]
        },
        {
            type: "name",
            name: "my-teapot",
            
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
When we then do a pick on our scene, we'll get the name attribute of the ````name```` node that contains the [[geometry]] that intersects the mouse position. If we pick either of the spheres in our example scene, we'll get the "my-spheres" name in our hit result.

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