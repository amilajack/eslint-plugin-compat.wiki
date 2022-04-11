[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# Road Map
### Release 1.0.0:
- [x] Caniuse support
- [x] [`mdn-browser-compat-data`](https://github.com/mdn/browser-compat-data) support
- [x] Descriptive Error messages (as shown in readme)
- [x] Better API coverage (ex. `fetch`, `TypedArray`'s, `PaymentRequest`)
- [x] `browserslist` integration
- [x] Documentation of usage (ex. usages of polyfills)

### Release 2.0.0:
- [ ] [#26](https://github.com/amilajack/eslint-plugin-compat/issues/26): Allow Duck-typing checks for conditional API compat logic
- [ ] Integrate [compat-db](https://www.github.com/amilajack/compat-db)

### Release 3.0.0:
- [ ] Integration with type systems (flow/typescript) for better static analysis insight
- [ ] Kangax Compat Table support (for babel coverage). If feature used not supported by babel, throw error
- [ ] #61: Prevent the usage of experimental API's
- [ ] Allow `development` and `production` rules. (ex. `compat/production: 2, compat/development: 1`) will cause eslint to warn when using unsupported api's in development `browserlist` targets.
- [ ] Add support for syntax feature detection, ex. arrow fn's not supported in IE, etc