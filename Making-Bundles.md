#Overview
- Each bundle has its own folder in `nodecg/bundles/`
- Each bundle _should_ be its own git repository
- A [nodecg.json](https://github.com/nodecg/nodecg/wiki/nodecg.json) file is **required** in the root directory of your bundle
- Your bundle may run code on the server via an [extension](https://github.com/nodecg/nodecg/wiki/Extensions)
- All bundle code (extension, view, and dashboard) has access to the [NodeCG API](https://github.com/nodecg/nodecg/wiki/Using-the-API)
- A bundle may have multiple panels and multiple views, though most will only have one of each
