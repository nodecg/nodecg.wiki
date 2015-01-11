Aside from making the [NodeCG API](https://github.com/nodecg/nodecg/wiki/Using-the-API) accessible, NodeCG does not interfere with view pages in any way.

While [extensions](https://github.com/nodecg/nodecg/wiki/Extensions) and [dashboard panels](https://github.com/nodecg/nodecg/wiki/Dashboard-Panels) are somewhat opinionated in their implementations, views are completely unrestricted. NodeCG imposes no policies, restrictions, or guidelines on how you should make your view. There are so many ways to accomplish animations in HTML that it would be impossible for us to account for them all. Instead, all view files are served raw, directly to the browser, with no additional processing on NodeCG's part.

Any files that you place in your bundle's `view` folder will be accessible from `http://your.nodecg.url:PORT/view/your-bundle/`. For example, the file `view/picture.png` can be accessed from `http://your.nodecg.url:PORT/view/your-bundle/picture.png`.

###Markup
NodeCG offers no alternative rendering engines for markup by default. If you wish to serve your view markup as something other than pure HTML, you can add a [custom route](https://github.com/nodecg/nodecg/wiki/Extensions#how-can-i-define-a-custom-route-for-my-bundle) to your bundle's extension. In most cases though, compiling your markup to HTML in a build process is best, as it reduces load times.

###Javascript
To access the NodeCG API, you must include `/viewsetup.js` in your markup and wait for the `ncgReady` event to be fired. More information can be found in the [API documentation](https://github.com/nodecg/nodecg/wiki/Using-the-API#from-a-view).

###CSS
Similar to markup, CSS is served raw with no special rendering engines. You can add a [custom route](https://github.com/nodecg/nodecg/wiki/Extensions#how-can-i-define-a-custom-route-for-my-bundle) to your bundle's extension if you wish to serve something other than pure CSS, but static compilation is preferred for speed.