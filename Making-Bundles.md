#Overview
- Each bundle has its own folder in `nodecg/bundles/`
- Each bundle _should_ be its own git repository
- Bundles are composed of views, extensions, and dashboard panels
 - [Views](https://github.com/nodecg/nodecg/wiki/Views) are the actual graphics to be rendered
 - [Dashboard panels](https://github.com/nodecg/nodecg/wiki/Dashboard-Panels) are used to control the view
 - [Extensions](https://github.com/nodecg/nodecg/wiki/Extensions) are server-side code used to extend the core of NodeCG
- A [nodecg.json](https://github.com/nodecg/nodecg/wiki/nodecg.json) file is **required** in the root directory of your bundle
- Your bundle may run code on the server via an [extension](https://github.com/nodecg/nodecg/wiki/Extensions)
- All bundle code (extension, view, and dashboard) has access to the [NodeCG API](https://github.com/nodecg/nodecg/wiki/Using-the-API)
- A bundle may have multiple panels and multiple views, though most will only have one of each

To render graphics, make a [view](https://github.com/nodecg/nodecg/wiki/Views).  
To control your graphics, make a [dashboard panel](https://github.com/nodecg/nodecg/wiki/Dashboard-Panels).  
To run code on the server and extend the core of NodeCG, make an [extension](https://github.com/nodecg/nodecg/wiki/Extensions).

###Example bundle file structure
```
my-bundle
|-- dashboard
|    |-- panels.json
|    |-- myPanel.jade
|    |-- myPanel.js
|    |-- myPanel.css  
|-- view
|    |-- index.html
|    |-- style.css
|    |-- script.js
|-- extension.js
|-- nodecg.json
```