**NOTE: This only works in `v2` of this plugin**

1. Search the feature on [caniuse.com](http://www.caniuse.com).
2. Get the link to the feature (click on the `#` icon)

<img src="https://raw.githubusercontent.com/amilajack/eslint-plugin-compat/master/img/feature-tag-example.png" width="500">

3. Add the id to the feature in the url `polyfills` in your `.eslintrc`. For example, the url for the caniuse webassembly page is `http://caniuse.com/#feat=wasm`. The id for this feature is `wasm`.
Example:
```js
// ...
  settings: {
    polyfills: ['wasm']
  }
}
```