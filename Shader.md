The **shader** node is a subtype of [[node]] that allows us to define custom GLSL-based shaders within our scene graphs. Ordinarily SceneJS takes care of all shader generation for us, but when we need custom effects like wobbling, glow, post-processing etc that's when this node is useful.

* The `shader` node has two modes of use: **Function Injection**, in which we hook custom GLSL functions into the shaders that SceneJS generates, and **Shader Replacement**, where we completely replace the SceneJS shaders

* We can also compose our shader programs from multiple `shader` nodes arranged in hierarchies, which allows us to reuse portions of custom GLSL across many different custom shader programs.

* The `shader` node allows us to set values at any time for `uniform` variables within our GLSL, which we can also do via additional [[shaderParams]] nodes.

* The `shader` node takes a similar approach to the [COLLADA 1.4 Specification](http://bit.ly/qlA5k3).


## Function Injection

In the example below we'll hook a couple of functions into SceneJS' internally-generated vertex and fragment shaders to animate the vertex position and material alpha. We'll also define a `time` uniform to drive the animations, which is then a parameter of our shader for which we'll configure an initial value. The complete list of available hooks is listed next.

````javascript
//...

{
    type: "shader",
    id: "myShader",

    shaders: [

        // Vertex shader:

        {
            stage:  "vertex",

            // GLSL vertex shader fragment containing a custom function:

            code: [
                "uniform float time;",

                "vec4 myModelPosFunc(vec4 pos){",
                "   pos.x=pos.x+sin(pos.x*5.0+time+10.0)*0.1;",
                "   pos.y=pos.y+sin(pos.y*5.0+time+10.0)*0.1;",
                "   pos.z=pos.z+sin(pos.z*5.0+time+10.0)*0.1;",
                "   return pos;",
                "}"],

            // Bind our custom function to a SceneJS vertex shader hook

            hooks: {
                modelPos: "myModelPosFunc"
            }
        },

        // Fragment shader:

        {
            stage:  "fragment",

           // GLSL fragment shader fragment containing a custom function:

            code:  [
                "uniform float time;",

                "float myMaterialAlphaFunc(float alpha){",
                "   return alpha+sin(time2);",
                "}"
            ],

            // Bind our custom function to a SceneJS vertex shader hook:

            hooks: {
                materialAlpha:  "myMaterialAlphaFunc"
            }
        }
    ],

    // Optional values for uniforms within our vertex and fragment GLSL:

    params: {
        time: 0.0
    },


    nodes: [

        // This teapot will enjoy our customised shaders:

        {
            type : "teapot"
        }
    ]
}

//...
````

* See how these particular functions accept and return a value
* We can define just the vertex or fragment shader if we wish
* The `params` are optional

### Vertex Shader Hooks
In the vertex shader we have hooks to intercept and return the vertex position in each coordinate space - we can use these to return modified positions:

* `vec4 modelPos(vec4)` 
* `vec4 worldPos(vec4)` 
* `vec4 viewPos(vec4)`  

### Fragment Shader Hooks
In the fragment shader we have hooks to intercept fragment positions and normals in each coordinate space:

* `void worldPos(vec4)`      - _Fragment orld position not modifiable_
* `void viewPos(vec4)`       - _Fragment view position not modifiable_
* `vec3 worldNormal(vec3)` 
* `vec3 viewNormal(vec3)`  

Hook for intercepting the world-space vector from fragment to eye position:

* `void worldEyeVec(vce4)` 

Hooks for intercepting and modifying state set by [[material]] nodes:

* `vec3 materialBaseColor(vec3)`
* `float materialAlpha(float)`
* `float materialEmit(float)`
* `float materialSpecular(float)`
* `vec3 materialSpecularColor(vec3)`
* `float materialShine(float)`

And finally a hook for intercepting and returning the final fragment colour before it is output by the shader:

* `vec4 pixelColor(vec4)`

## Shader Replacement 

TODO

## Composed Shaders

Multiple `shader` nodes may be arranged in a hierarchy to compose shader programs from chunks. 

````javascript

//----------------------------------------------------------------------
// Our parent shader from the previous example, comments stripped out
//----------------------------------------------------------------------

{
    type: "shader",
    id: "myShader",

    shaders: [
        {
            stage:  "vertex",            
            code: [
                "uniform float time;",
                "vec4 myModelPosFunc(vec4 pos){",
                "   pos.x=pos.x+sin(pos.x*5.0+time+10.0)*0.1;",
                "   pos.y=pos.y+sin(pos.y*5.0+time+10.0)*0.1;",
                "   pos.z=pos.z+sin(pos.z*5.0+time+10.0)*0.1;",
                "   return pos;",
                "}"
            ],            
            hooks: {
                modelPos: "myModelPosFunc"
            }
        },
        {
            stage:  "fragment",
            code:  [
                "uniform float time;",
                "float myMaterialAlphaFunc(float alpha){",
                "   return alpha+sin(time2);",
                "}"
            ],
            hooks: {
                materialAlpha:  "myMaterialAlphaFunc"
            }
        }
    ],
    params: {
        time: 0.0
    },

    nodes: [

        //----------------------------------------------------------------------------------------
        // A child shader node to hook in one more function to update the outgoing fragment colour
        //----------------------------------------------------------------------------------------

        {
            type: "shader",
            shaders: [
                {
                    stage:  "fragment",
                    code:  [
                        "vec4 myPixelColorFunc(vec4 color){",
                        "   color.b = color.b + sin(time)*0.3;",
                        "   return color;",
                        "}"
                    ],
                    hooks: {
                        pixelColor: "myPixelColorFunc"
                    }
                }
            ],

            nodes: [
                {
                    type: "translate",
                    x: 5.0,
                    nodes: [
                        {
                            type : "teapot"
                        }
                    ]
                }
            ]
        }
    ]
}
//...
````
