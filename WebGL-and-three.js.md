## WebGL

WebGL is an exciting new technology supported by all modern web browsers which gives access to OpenGL <sup>1</sup> through Javascript in the web browser. OpenGL and its variants<sup>2</sup> are graphics APIs supported by almost every modern graphics card.

Unfortunately, OpenGL is notorious for its [boilerplate](https://en.wikipedia.org/wiki/OpenGL_Utility_Toolkit). Rendering something as simple as a rotating cube requires a significant amount of reading and math. WebGL doesn't fare much better.

Fortunately, we have [threejs](http://threejs.org/). Three.js is a javascript library which handles most of the boilerplate for a WebGL application. It hides all of the routine math (like matrix transformations and rotating models) behind an intuitive interface, which makes a simple cube-rotating application [much more manageable](http://jsfiddle.net/patvrorq/) to someone new to computer graphics. It is because of this ease-of-use that all of our graphics code is done through three.js.

## Requirements

three.js is currently in alpha. It is young with a thriving community, and looks to be a very promising library for long-term web-based graphics programming. Our major requirements for choosing a library were (1) no flash, (2) strong community and lasting presence, and (3) easy to use. three.js meets all of these with flying colors.

## Performance Considerations

Most abstractions come at some cost. They improve development time, but hide important details and can cause problems with performance. For an extreme example, consider the performance of Python versus C++. Several times we ran into performance bottle necks - our original engine could barely muster 10,000 cylinders on decent hardware, where as we now render over 100,000 and can remove and re-add them to the scene very quickly. But this wasn't the fault of an excessive abstraction over WebGL; it was the fault of poor resource management. Instead of adding 10,000 cylinders to the scene, we combine them (since they never need to move) into a single geometry, using [BufferGeometry](http://threejs.org/docs/#Reference/Core/BufferGeometry), and add that single object. Minimizing the number of calls into WebGL (which lives in the land of C and C++) improved performance significantly. In general, function calls into native code are very expensive (relative to the native code), so reducing them, even with the overhead of more JavaScript objects, improves performance by leaps and bounds.

## Future Work

Overall, we're very satisfied with the performance we get from three.js, despite it being an abstraction over an abstraction over a low-level API. There may be room for further improvement with the use of [instanced arrays](http://blog.tojicode.com/2013/07/webgl-instancing-with.html), which are not directly supported through three.js yet, but we decided against that direction due to time and complexity considerations. The current development branch of three.js includes support for [InstancedBufferGeometry](https://github.com/mrdoob/three.js/blob/dev/src/core/InstancedBufferGeometry.js). Preliminary tests seem promising.

For more details, please see the [Future Work](https://github.com/CSM-FieldSession-Newmont-2015/GoldViewer/wiki/Future-Work#instancing) page.

***

######  Footnotes

**1**: WebGL is its [own flavor](https://en.wikipedia.org/wiki/WebGL), but it's largely a subset.

**2**: [WebGL](https://en.wikipedia.org/wiki/WebGL) and [OpenGL ES](https://en.wikipedia.org/wiki/OpenGL_ES) are mostly subsets for non-traditional environments, like web browsers and smart phones.