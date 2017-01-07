# Road Map
### Release 1.0.0: Proof of Concept
- [x] Caniuse support
- [x] Descriptive Error messages (as shown in readme)
- [x] Better API coverage (ex. `fetch`, `TypedArray`'s, `PaymentRequest`)
- [ ] `browserslist` integration
- [x] Documentation of usage (ex. usages of polyfills)

### Release 2.0.0: Range targeting
- [ ] Migrate to [https://github.com/MicrosoftEdge/APICatalogData](https://developer.microsoft.com/en-us/microsoft-edge/platform/catalog) (waiting on [#5](https://github.com/MicrosoftEdge/APICatalogData/issues/5))

### Release 3.0.0: Babel/browserlist integration
- [ ] Use configuration from `babel-preset-env` for targets
- [ ] Kangax Compat Table support (for babel coverage). If feature used not supported by babel, throw error