To make parts of our scene pickable, we wrap them in **name** nodes:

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
                    type: "spheres"
                }
            ]
        },
        {
            type: "name",
            id: "my-teapot",
            
            nodes: [
                {
                    type: "teapots"
                }
            ]
        }
    ]
}
````

Then we can do a pick operation on the scene to find the **name** that contains [[geometry]] that intersects our mouse position:

````javascript
var pickRecord = scene.pick(coords.x, coords.y);

if (pickRecord) {
    alert("Picked 'name' node with id '" + pickRecord.nodeId + 
             "' at canvasX=" + pickRecord.canvasX + ", canvasY=" + pickRecord.canvasY);
} else {
    alert("Nothing picked");
}
````

## Performance

* Picking is optimised for things like mouseover, where the pickbuffer is retained for multiple picks between frames (IE. no re-render for each pick)