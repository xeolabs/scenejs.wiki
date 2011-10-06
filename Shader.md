The **shader** node is a subtype of [[node]] that allows us to define custom GLSL-based shaders within our scene graphs. Ordinarily SceneJS takes care of all shader generation for us, but when we need custom effects like wobbling, glow, post-processing etc that's when this node is useful.

The node has two modes of use:

1. **function injection** - where we hook custom GLSL functions into the shaders that SceneJS generates
2. **shader replacement** - where we completely replace the SceneJS shaders

### Function Injection

#### Vertex Shader
In the vertex shader we have three hooks for functions to intercept and return the vertex position - we can use these to return modified positions:

* `vec4 modelPos(vec4)` - intercepts the model-space vertex position
* `vec4 worldPos(vec4)` - intercepts the world-space vertex position
* `vec4 viewPos(vec4)`  - intercepts the view-space vertex position

#### Fragment Shader
In the fragment shader we have hooks to intercept the fragment position in each coordinate space - note that we are not allowed to modify the positions in this shader, so they don't return anything. We can however `discard` the fragment within these functions for clipping effects.
* `void worldPos(vec4)`
* `void viewPos(vec4)`
* `void worldEyeVec(vce4)`
* `void worldNormal(vec3)`
* `void viewNormal(vec3)`

We also have hooks for intercepting and modifying the state set by [[material]] nodes:
* `vec3 materialBaseColor(vec3)`
* `float materialAlpha(float)`
* `float materialEmit(float)`
* `float materialSpecular(float)`
* `vec3 materialSpecularColor(vec3)`
* `float materialShine(float)`

And finally a hook for intercepting and possibly modifying the final fragment colour before it is output by the shader:
* `vec4 pixelColor(vec4)`

### Shader Replacement 

We may replace either or both of the vertexfragment 
, but may optionally use various `uniform` and/or `var` values that SceneJS writes

