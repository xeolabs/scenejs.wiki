The **shader** node is a subtype of [[node]] that allows us to define custom GLSL-based shaders within our scene graphs. Ordinarily SceneJS takes care of all shader generation for us, but when we need custom effects like wobbling, glow, post-processing etc that's when this node is useful.

The node has two modes of use:

1. **Function Injection** - where we hook custom GLSL functions into the shaders that SceneJS generates
2. **Shader Replacement** - where we completely replace the SceneJS shaders

SceneJS shader customisation took some cues from the [COLLADA 1.4 Specification](http://www.collada.org/mediawiki/index.php/GLSL_Example_Effect_(COLLADA_1.4.1)).

## Function Injection

### Vertex Shader Hooks
In the vertex shader we have hooks to intercept and return the vertex position in each coordinate space - we can use these to return modified positions:

* `vec4 modelPos(vec4)` 
* `vec4 worldPos(vec4)` 
* `vec4 viewPos(vec4)`  

### Fragment Shader Hooks
In the fragment shader we have hooks to intercept the fragment position in each coordinate space - note that we are not allowed to modify the positions in this shader, so they don't return anything. We can however `discard` the fragment within these functions for clipping effects.

* `void worldPos(vec4)`
* `void viewPos(vec4)`

Hooks for intercepting vectors used for lighting calculations:

* `void worldEyeVec(vce4)` - world-space vector from fragment to eye position
* `void worldNormal(vec3)` - world-space vertex normal
* `void viewNormal(vec3)`  - view-space vertex normal

Hooks for intercepting and modifying state set by [[material]] nodes:

* `vec3 materialBaseColor(vec3)`
* `float materialAlpha(float)`
* `float materialEmit(float)`
* `float materialSpecular(float)`
* `vec3 materialSpecularColor(vec3)`
* `float materialShine(float)`

And finally a hook for intercepting and possibly modifying the final fragment colour before it is output by the shader:

* `vec4 pixelColor(vec4)`

## Shader Replacement 

TODO
