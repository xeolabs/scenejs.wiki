The MorphGeoLoader interface defines the API for an [[SceneJS.Service|IoC service]] which provides a means for [[morphGeometry]] nodes to load data from sources such as [binary streams](https://developer.mozilla.org/en/using_xmlhttprequest#Handling_binary_data). The [[geometry]] node relies on a similar interface defined by the [[GeoLoader Service]].

There is only one method in the service's API:

* ````loadMorphGeometry(streamId, callback)```` - asynchronously loads morph targets from a stream/resource

The parameters are:

* ````streamId```` - Logical ID of binary stream, or set of streams if there is to be an individual stream for each array. It's up to the service implementation to resolve ID to the stream(s).
* ````callback```` - Callback function to consume the JavaScript typed arrays that will be provided by the service.

###Defining a Service

Here we'll define a stub loader service that just provides a mock "stream" through which simple list of morph targets is available. We'll reference the stream with a [[morphGeometry]] node within our scene graph, further below.

````javascript
function MyMorphGeoLoader() {

    this.loadMorphGeometry = function(id, callback) {
        if (id == "my-morph-geo-stream") {
            callback({

                keys: [
                    0, 1, ...

                ],

                targets: [
                    {
                        positions : new Float32Array([ ... ]),
                        normals: new Float32Array([ ... ]),
                        uv: new Float32Array([ ... ])

                    },

                    {
                        positions : new Float32Array([ ... ]),
                        normals: new Float32Array([ ... ]),
                        uv: new Float32Array([ ... ])
                    },

                    //... more targets ..

                ]
            });

        } else {
            throw "Can't find morphGeometry stream: '" + id + "'";
        }
    };
}
````

Register the service implementation:

````javascript
SceneJS.Services.addService(SceneJS.Services.MORPH_GEO_LOADER_SERVICE_ID, new MyMorphGeoLoader());
````

###Using the Service

To use the service, we define a [[morphGeometry]] node that sources its arrays from a stream identified by an ID:

````javascript
{
    type: "morphGeometry",
    stream: "my-morph-geo-stream"  // Our service resolves this to the morph data
}
````