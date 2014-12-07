**Minimize active `video` tags**  
For animations that are always the same, pre-rendering them as webm video (which supports alpha transparency) is an option. However, care must be taken to remove these `video` nodes from the DOM when they are not in use. Even if a `video` tag is not currently playing, simply having it in the DOM can impact performance.

**Minimize alpha pixels**  
Alpha is expensive to render. Try to keep your images and videos with alpha cropped as much as possible.

**Avoid multiple CSS masks**  
[CSS masks](http://www.html5rocks.com/en/tutorials/masking/adobe/) have their uses, but layering multiple masks in a scene can lead to significant performance reductions. When possible, use a culling `div` with `overflow: hidden` instead.