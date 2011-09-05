The `light` node is a [[node]] subtype that defines a light source which works in combination with [[material]] nodes within the scene to illuminate [[geometry]] nodes.

![Light source](http://scenejs.wikispaces.com/file/view/pos-light.jpg)

As shown in the example below, they are positioned within the scene graph to illuminate [[geometry]] that's visited downstream from them during scene traversal (SceneJS traversal happens depth-first, working down the page).

Multiple `light` nodes may appear anywhere in the scene graph, the number of which is only limited by the number of `varying vec4` variables your GLSL implementation supports, one of which is used for each light.

SceneJS does not create any default light sources for you, so if you have non-emissive [[material]]s with no lights you may not see anything in your scene until you add a light.

Currently, two modes of light are supported: point and directional. Point lights have a location, like a lightbulb, while directional only have a vector that describes their direction, where they have no actual location since they are an infinite distance away.

Therefore, each of these two light modes have slightly different properties, shown below.

##Point Light

````javascript
{
    type: "light",

    /* Mode of our light - available modes are "point" and "dir"
     */
    mode: "point",

    /* Our light source's colour
     */
    color: { r: 1.0, g: 1.0, b: 0.0 },

    /* Our light will contribute to both the quantities of
     * specular and diffuse light that will hit our teapot.
     */
    diffuse: true,
    specular: true,

    /* The point light's position
     */
    pos: { x: 0, y: 0, z: 0},

    /* Since our light has a position, it therefore has
     * a distance over which its intensity can attenuate.
     */
    constantAttenuation: 1.0,
    linearAttenuation: 0.0,
    quadraticAttenuation: 0.0
},
{
    type: "material",
    baseColor:               { r: 0.6, g: 0.2, b: 0.2 },
    specularColor:           { r: 0.9, g: 0.9, b: 0.2 },
    emit:                     0.0,
    specular:                 0.9,
    shine:                    6.0,
    nodes: [
        {
            type: "teapot"
        }
    ]
}
````

##Directional Light

````javascript
{

    type: "light",

    /* Mode of our light - available modes are "point" and "dir"
     */
    mode: "dir",

    /* Colour of our light
     */
    color: { r: 1.0, g: 1.0, b: 0.0 },

    /* Our light will contribute to both the quantities of
     * specular and diffuse light that will hit our teapot.
     */
    diffuse: true,
    specular: true,

    /* The directional light's direction, a vector from the
     * origin of this coordinate system (which is in this
     * case the view coordinate system, since our light is
     * not within any no modelling transform nodes).
     *
     * The direction vector is calculated by mouse handlers and
     * injected into the scene's render method.
     */
    dir: {  x: 0, y: 0, z: -1.0 },

    /* Note the absence of attenuation properties;
     * unlike a point light, a directional light has no
     * position, and is therefore not subject to attenuation
     * since it is at an infinite distance.
     */
},
{
    type: "material",
    baseColor:               { r: 0.6, g: 0.2, b: 0.2 },
    specularColor:           { r: 0.9, g: 0.9, b: 0.2 },
    emit:                     0.0,
    specular:                 0.9,
    shine:                    6.0
    nodes: [
        {
            type: "teapot"
        }
    ]
}
````