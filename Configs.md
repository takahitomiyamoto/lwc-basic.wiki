# 各種設定

## Prettier Config

「VSCodeQuickstart」プロジェクトのルートに .prettierrc ファイルがすでに自動生成されているはずです。
このファイルの中身を以下で置き換えましょう。

```json
{
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "quoteProps": "as-needed",
  "jsxSingleQuote": true,
  "trailingComma": "none",
  "bracketSpacing": false,
  "jsxBracketSameLine": false,
  "arrowParens": "always",
  "htmlWhitespaceSensitivity": "css",
  "endOfLine": "auto",
  "overrides": [
    {
      "files": "**/lwc/**/*.html",
      "options": { "parser": "lwc" }
    },
    {
      "files": "*.{cmp,page,component}",
      "options": { "parser": "html" }
    }
  ]
}
```

## ESLint Config

.eslintrc.json ファイル

```json
{
  "plugins": ["@salesforce/eslint-plugin-aura"],
  "extends": [
    "@salesforce/eslint-config-lwc/recommended",
    "plugin:@salesforce/eslint-plugin-aura/recommended"
  ]
}
```

.eslintignore ファイル

```
**/lwc/**/*.css
**/lwc/**/*.html
**/lwc/**/*.json
**/lwc/**/*.svg
**/lwc/**/*.xml
.sfdx
```

---

<--
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Node)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Remote-Development)
-->
