If you want to add custom compatibility records, do the following:

```ts
type Record = {
  // Same as the protoChainId
  name: string,
  // Same as the protoChainId
  id: string,
  // The kind of API it is
  type: 'js-api' | 'css-api',
  // The possible ESLint AST node types the API is provided as
  astNodeType: Array<string>,
  // The prototype chain of the API (not including `.prototype.`)
  protoChain: Array<string>,
  // The concatenated version of protoChain
  protoChainId: string,
  object: string,
  property: string,
  recordMatchesNode: () => boolean
  // Return the versions of browsers the API does not support
  getUnsupportedTargets: () => Array<string>
};
```
The `records` property in settings takes an array of `Record`'s:
```js
// .eslintrc.js
module.exports = {
  // ...
  settings: {
    // ...
    records: [
      {
        type: 'js-api',
        name: 'document.querySelector',
        id: 'document.querySelector',
        astNodeType: 'MemberExpression',
        protoChain: ['document', 'querySelector'],
        protoChainId: 'document.querySelector',
        object: 'document',
        property: 'querySelector',
        recordMatchesNode(compatRecord, eslintAstNode, browsers) {
          return false;
        },
        getUnsupportedTargets() {
          return ['IE 10'];
        }
      }
    ]
  }
};
```