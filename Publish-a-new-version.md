## 1. Change the package name in `package.json`

Go to `package.json` and change the name to `@clearfashion/tevari`

## 2. Login to NPM

```
npm login
```

## 3. Publish

```
npm publish
```

## 4. Update version in repositories

Run `pnpm update @clearfashion/tevari` in both [brand-interface](https://github.com/Clothparency/brand-interface) and [nextjs_app_web](https://github.com/Clothparency/nextjs_app_web) repositories.

(If it's the first publication for this package, replace "@tevari/helpers" for "@clearfashion/tevari".)
