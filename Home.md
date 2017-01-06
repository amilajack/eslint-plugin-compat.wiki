# Road Map
### Release 1.0.0: Proof of Concept
- [x] Caniuse support
- [x] Descriptive Error messages (as shown in readme)
- [x] Better API coverage (ex. `fetch`, `TypedArray`'s, `PaymentRequest`)

### Release 2.0.0: Range targeting
- [ ] Migrate to [https://github.com/MicrosoftEdge/APICatalogData](https://developer.microsoft.com/en-us/microsoft-edge/platform/catalog) (waiting on [#5](https://github.com/MicrosoftEdge/APICatalogData/issues/5))
- [ ] Browser range targeting (ex. `targets: ['chrome >= 50', 'safari 7']`)
- [ ] Range precedence (ex. `targets: ['latest', 'safari']`), default: 'modern'
- [ ] Sane default targets
- [ ] Range aliases (ex. 'latest', 'modern', 'last two versions'), default: 'modern' (no IE, opera mini, last two versions)
- [ ] Documentation of usage (ex. usages of polyfills)
- [ ] Allow network requests to database for most recent updates. This way, plugin can update independently of database updates.

### Release 3.0.0: Babel/browserlist integration
- [ ] Use configuration from `babel-preset-env` for targets
- [ ] Kangax Compat Table support (for babel coverage). If feature used not supported by babel, throw error