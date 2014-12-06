Bundles can be easily configured via *.json config files in the `cfg` directory of NodeCG.

##Example
Say we have a bundle named `test-bundle`. If we create `nodecg/cfg/test-bundle.json` with the following contents:
```json
{ "myData": "hello" }
```

... that data can be accessed from the [NodeCG API](https://github.com/nodecg/nodecg/wiki/Using-the-API) via `nodecg.bundleConfig`:
```javascript
console.log(nodecg.bundleConfig.myData); // prints "hello"
```