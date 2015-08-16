### Embed erb in javascript

**Tip**:

* Do not embed erb in scss etc files that being required in javascript.
* Do not embed erb in files that need another webpack loader, that's unwise.

If you really want to embed erb in javascript so that you can use the `asset_path` method to get the asset file path, please put that piece code in a file that has no dependency. 

For example, here is a `_export_assets.js.erb`:

```js
// you can use module.exports in this file, but don't use require,
// because this file will be ignored by webpack parse so anything you want to required
// in this file will be ignored too.
module.exports = {
  logo: '<%= asset_path('site_logo.png') %>',
  css: '<%= asset_path('app.css') %>'
}
```

In another js file, you can require `_export_assets.js.erb`:

```js
// another js file
var assets = require('./path_to/_export_assets.js.erb');
console.log(assets);
```

### File changes doesn't apply to the parsed file.

1. Do `rake tmp:clear` to clear the cache files.

2. ~~Make sure install the NPM module `railshot-webpack-plugin` in `dependencies` instead of `devDependencies`.~~