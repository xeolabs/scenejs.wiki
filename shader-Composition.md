Multiple [[shader]] nodes may be arranged in a hierarchy to compose shader programs from chunks. This is useful when we want to reuse custom GLSL among many [[shaders]] scattered throughout our scenes.

### Example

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