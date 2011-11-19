The ````GeoLoader```` interface defines the API for a [[SceneJS.Service|IoC service]] which provides a means for [[geometry]] nodes to load data from sources such as [binary streams](https://developer.mozilla.org/en/using_xmlhttprequest#Handling_binary_data). The <span style="cursor: pointer;">[[morphGeometry]]</span> node relies on a similar interface defined by <span style="cursor: pointer;">[[MorphGeoLoader Service]]</span>.

There is only one method in the service's API: 

* ````loadGeometry(streamId, callback)```` - asynchronously loads geometry arrays associated with the given stream ID

The parameters are:

* ````streamId```` - Logical ID of binary stream, or set of streams if there is to be an individual stream for each array. It's up to the service implementation to resolve ID to the stream(s).
* ````callback```` - Callback function to consume the JavaScript typed arrays that will be provided by the service.

### Defining a Service

Here we'll define a stub loader service that just provides a mock "stream" through which simple a cube geometry is available. We'll reference the stream with a [[geometry]] node within our scene graph, further below.

````javascript
function MyGeoLoader() {

    this.loadGeometry = function(id, callback) {
        if (id == "my-geo-stream") {
            callback({
                primitive   : "triangles",
                positions   : new Float32Array([
                                  5, 5, 5,-5, 5, 5,-5,-5, 5,5,-5, 5,5,
                                  5, 5,5,-5, 5,5,-5,-5,5, 5,-5,5, 5,
                                  5,5, 5,-5,-5, 5,-5,-5, 5, 5, -5, 5,
                                  5,-5, 5,-5,-5,-5,-5,-5,-5, 5,-5,-5,
                                 -5,5,-5,-5,5,-5, 5,-5,-5, 5,5,-5,-5,
                                 -5,-5,-5,-5, 5,-5, 5, 5,-5
                              ]),
                normals     : new Float32Array([
                                  0, 0, -1,0, 0, -1, 0, 0, -1, 0, 0, -1,-1, 0, 0,-1, 0,
                                  0,-1, 0, 0,-1, 0, 0, 0, -1, 0,0, -1, 0,0, -1, 0,0, -1,
                                  0,1, 0, 0,1, 0, 0,1, 0, 0,1, 0, 0,0,1, 0, 0,1, 0,0,1,
                                  0,0,1, 0,0, 0,1,0, 0,1,0, 0,1,0, 0,1
                              ]),
                uv          : new Float32Array([
                                  5, 5,0, 5,0, 0, 5, 0,  0, 5,0, 0,5, 0,5, 5,5,0,5, 5,0,
                                  5,0, 0,5,5,0, 5,0, 0,5, 0,0, 0,5,0,5,5,0,5,0,0,5,0,5,5,0,5
                              ]),
                uv2         : null,
                indices     : new Int32Array([
                                  0, 1, 2, 0, 2, 3, 4, 5, 6, 4, 6, 7, 8, 9,10, 8,10,11,12,
                                  13,14, 12,14,15,16,17,18,16,18,19,20,21,22,20,22,23
                              ])
            });
        } else {
            throw "Can't find geometry stream: '" + id + "'";
        }
    };
}
````

Register the service implementation:

````javascript
SceneJS.Services.addService(SceneJS.Services.GEO_LOADER_SERVICE_ID, new MyGeoLoader());
````

### Using the Service

To use the service, we define a [[geometry]] node that sources its arrays from a stream identified by an ID:

````javascript
{
    type: "geometry",
    stream: "my-stream"  // Our service resolves this to the geometry data
}
````