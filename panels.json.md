Dashboard panels are defined in your bundle's `dashboard/panels.json` file. Unless a panel is defined here, it will not load.

##Schema
* `name` Name of your panel. Will be applied as a CSS class.
* `title` Display title of your panel
* `width` Optional. Must be a value between `1` and `8`. Defaults to `2`
* `file` Filename of your panel markup. Must be either a [Jade](http://jade-lang.com/) or HTML file
* `faIcon` Optional. [FontAwesome](http://fortawesome.github.io/Font-Awesome/icons/) icon displayed in your panel header. Defaults to `fa-question-circle`
* `viewUrl` Optional. The view URL that this panel controls. Defaults to `/view/BUNDLE_NAME`

##Example
```json
[
  {
    "name": "myPanel",
    "title": "My Panel",
    "width": 2,
    "file": "panel.jade",
    "faIcon": "fa-meh-o",
    "viewUrl": "/view/my-bundle/custom.html"
  }
]
```