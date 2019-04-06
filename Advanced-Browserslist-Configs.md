Use development and production configurations in `package.json`
```jsonc
{
  // ...
  "browserslist": {
    "development": ["last 2 versions"],
    "production": ["last 4 versions"]
  }
}
```

## Inline ESlint Config

```jsonc
{
  // ...
  "rules": {
    "compat/compat": ["error", "defaults, not ie < 9"]
  }
}
```