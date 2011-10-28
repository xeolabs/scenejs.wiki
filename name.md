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

Then you can do a pick on your scene to find the **name** that contains [[geometry]] that intersects your mouse position:

````javascript
var pickRecord = scene.pick(45, 150);  // Canvas coordinates

if (pickRecord) {
    alert("Picked 'name' node(s) with name '" + pickRecord.name + 
             "' at canvasX=" + pickRecord.canvasX + ", canvasY=" + pickRecord.canvasY);
} else {
    alert("Nothing picked");
}
````

## Notes

* The pick result contains the **name** attribute of the picked ````name```` node (or nodes). This allows multiple ````name```` nodes to have the same name.
* Child names override parent names
* Picking is optimised for things like mouseover; the pickbuffer is retained and remains bound as long as a new frame is not rendered