The **colortrans** node applies transforms to the colours of [[geometry]] nodes in its subgraph. This node can be used to efficiently create effects (like fading, highlighting and flashing) on entire subgraphs, without having to touch [[material]] nodes. It's applied within fragment shaders as the final step after all other rendering effects (as applied by nodes like [[texture]], [[light]] etc.) have been applied.

###Saturation

When a **saturate** attribute is specified, colortrans will increase or decrease colour saturation. A negative value will de-saturate, while a positive value saturates. Allowed saturation range is [-1.0 - 1.0] where 0.0 will cause no change. Also, note that colour channels are always clamped to the range [0.0, 1.0].

The following example de-saturates the colours of all geometries in the subgraph by 50%:

````javascript
{
    type: "colortrans",

    saturation: -0.5,

    nodes: [
        // Subnodes..
    ]
}
````

###Scale

The **scale** attribute specifies amounts by which red, green, blue and alpha channels are scaled. In this example, we're increasing the red and green channels, leaving blue and alpha untouched:

````javascript
{
    type: "colortrans",

    scale: { r: 2, g: 2, b: 0 },

    nodes: [
        // Subnodes..
    ]
}
````

###Add

The **add** attribute specifies amounts by which red, green, blue and alpha channels are increased or decreased. In this example we're increasing the blue channel by 0.3:

````javascript
{
    type: "colortrans",

    add: { b: 0.3 },

    nodes: [
        // Subnodes..
    ]
}
````

##Precedence

Colour transforms are applied in the following order of precedence (top to bottom):

1. saturation,
1. scale
1. add