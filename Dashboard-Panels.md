Dashboard panels are the interface used to control the view(s) of your bundle. Panels are defined in your bundle's [`dashboard/panels.json`](https://github.com/nodecg/nodecg/wiki/panels.json) file.

## Markup
Panel markup can be written in either [Jade](http://jade-lang.com/) or pure HTML. If a panel is written in Jade, it will have access to both the [bundle config](https://github.com/nodecg/nodecg/wiki/Bundle-configs) and the [NodeCG config](https://github.com/nodecg/nodecg/wiki/config.json) as locals `bundleConfig` and `ncgConfig`, respectively. For example, the following Jade markup is valid:
```jade
if bundleConfig.myBoolean
    p myBoolean is a truthy value: #{ bundleConfig.myBoolean }
else
    p myBoolean is a falsey value: #{ bundleConfig.myBoolean }
```

## Javascript
The NodeCG Dashboard uses [jQuery](https://jquery.com/). Dashboard javascript does not need to be written in any kind of closure, as it is automatically wrapped in a closure when being added to the dashboard. Additionally, no extra code needs to be written to access the [NodeCG API](https://github.com/nodecg/nodecg/wiki/Using-the-API) from the dashboard; the `nodecg` variable can be accessed right away.

Dashboard javascript also has access to a `$bundle` helper. This is a jQuery selector that targets all of your bundle's panels, and can be used as shorthand to easily scope code to your bundle. To further scope code down to a specific panel, the following snippet can be used:
```javascript
// Replace PANEL_NAME with the value of your panel's 'name' field from panels.json
var panel = $bundle.filter('.PANEL_NAME');
```

## CSS
NodeCG uses [Bootstrap 3](http://getbootstrap.com/css/). If the built-in classes aren't adequate for your panel, you may define custom styles via *.css files in your bundle's `dashboard` folder. Dashboard styles are regular CSS. Extra care must be taken to ensure that any styles you define do not interfere with other panels. 

Every panel has the bundle name and panel name properties applied as classes. For example, a panel named `test-panel` in a bundle named `test-bundle` would have the classes `.test-bundle .test-panel`.

To target all panels in your bundle:
```css
.my-bundle {
  /* define bundle-wide dashboard properties here */
}
```

To target a specific panel in your bundle:
```css
.my-bundle.my-panel {
  /* define panel-specific dashboard properties here */
}
```