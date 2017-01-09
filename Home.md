# Road Map
### Release 1.0.0: Proof of Concept
- [x] Caniuse support
- [x] Descriptive Error messages (as shown in readme)
- [x] Better API coverage (ex. `fetch`, `TypedArray`'s, `PaymentRequest`)
- [x] `browserslist` integration
- [x] Documentation of usage (ex. usages of polyfills)

### Release 2.0.0: Range targeting
- [ ] Migrate to [https://github.com/MicrosoftEdge/APICatalogData](https://developer.microsoft.com/en-us/microsoft-edge/platform/catalog) (waiting on [#5](https://github.com/MicrosoftEdge/APICatalogData/issues/5))
- [ ] Determine is an API is polyfillable
- [ ] Include mappings to spec name
- [ ] Allow `development` and `production` rules. (ex. `compat/production: 2, compat/development: 1`) will cause eslint to warn when using unsupported api's in development `broweserlist` targets.

### Release 3.0.0: Babel/browserlist integration
- [ ] Integration with type systems (flow/typescript) for better static analysis insight
- [ ] Kangax Compat Table support (for babel coverage). If feature used not supported by babel, throw error