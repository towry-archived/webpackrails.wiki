### Embed erb in javascript

I will update this wiki by tomorrow.

#### Note

If something wrong, like `method 'asset_path' not defined`, please check if you have use `react-rails` gem. You can use `react-rails` gem, but just don't name your webpack entry file with `components.js`, because that file will be always pass to react rails processor, and wont be processed by erb template.

### File changes doesn't apply to the parsed file.

1. Do `rake tmp:clear` to clear the cache files.

2. ~~Make sure install the NPM module `railshot-webpack-plugin` in `dependencies` instead of `devDependencies`.~~