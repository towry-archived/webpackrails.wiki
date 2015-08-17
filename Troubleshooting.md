### Embed erb in javascript

> If you are using `react-rails`, please use the `>= 1.1.0` version. Otherwise, there will be an `asset_path method not defined` error.

You need [erb-loader](http://github.com/towry/erb-loader) to process js file that contains erb code. for example:

```js
require('erb-loader!./path_to/test.js.erb');
```

In your webpack config file, please specific the rails root path:

```js
// file: webpack.config.js
module.exports = {
  webpackrails: {
    root: __dirname  // path to the rails root
  }
}
```

In your `config/application.rb` file, put this: `config.webpackrails.embed_erb = true`.

See the fully [example](https://github.com/towry/webpackrails-example/tree/test_embed_erb).

### File changes doesn't apply to the parsed file.

1. Do `rake tmp:clear` to clear the cache files.

2. ~~Make sure install the NPM module `railshot-webpack-plugin` in `dependencies` instead of `devDependencies`.~~