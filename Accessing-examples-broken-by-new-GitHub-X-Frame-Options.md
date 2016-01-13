On January 13, 2016, GitHub suddenly set ````X-Frame-Options```` to ````DENY```` in the HTTP headers of GitHub Pages.

This breaks all GitHub pages that are embedded in iframes, including (at least) the examples galleries for [SceneJS](http://scenejs.org/examples), [xeoEngine](http://xeoengine.org/examples) and [THREE.js](http://xeoengine.org).

Therefore, we need to redesign those examples browsers so that they don't rely on iframes.  Until then, for [SceneJS](http://scenejs.org/examples) and [xeoEngine](http://xeoengine.org/examples), you'll need to access the example pages directly. 

### SceneJS

For example, to access the SceneJS Spherical Billboards demo, instead of going to: 

http://scenejs.org/examples/index.html#billboards_spherical

go to this link instead:

http://scenejs.org/examples/billboards_spherical.html

Note that you need to replace the '**#**' with '**\**' and add '**.html**' to the end of the URL. 

### xeoEngine

Similarly, to access the xeoEngine Spherical Billboards demo, instead of going to: 

http://xeoengine.org/examples/#billboards_spherical

go to this link instead:

http://xeoEngine.org/examples/billboards_spherical.html


