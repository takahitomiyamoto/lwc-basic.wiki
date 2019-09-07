# VS Code 拡張機能の追加

さきほど VS Code の拡張機能の Salesforce Extension Pack をインストールしましたが、他にも開発に欠かせない拡張機能が豊富に存在します。
ぜひインストールしましょう。

| No. | 必須 | 名前                                                                                                           | オススメポイント                                     |
| :-- | :--: | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| 1   |  Y   | [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer) | 括弧のペアを色付きで把握できる                       |
| 2   |  Y   | [Codey Midnight](https://marketplace.visualstudio.com/items?itemName=salesforce.codey-midnight)                | Salesforce 開発にぴったりのダークテーマ              |
| 3   |  Y   | [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)        | コードを綺麗に整形してくれる                         |
| 4   |  Y   | [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)                         | TODO コメントを一覧化できる                          |
| 5   |  Y   | [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)              | 余分なスペースを削除してくれる                       |
| 6   |  Y   | [zenkaku](https://marketplace.visualstudio.com/items?itemName=mosapride.zenkaku)                               | 余分な全角スペースをハイライトしてくれる             |
| 7   |      | [Apex PMD](https://marketplace.visualstudio.com/items?itemName=chuckjonas.apex-pmd)                            | Apex コードの静的解析を実行できる                    |
| 8   |      | [Codey High Noon](https://marketplace.visualstudio.com/items?itemName=salesforce.codey-high-noon)              | Salesforce 開発にぴったりのライトテーマ              |
| 9   |      | [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)                     | Git のブランチの状況を視覚的にわかりやすく把握できる |
| 10  |      | [GitHub Pull Requests](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)  | VS Code 上で GitHub のプルリクエストに対応できる     |
| 11  |      | [GitLens — Git supercharged](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)              | Git のコミットの履歴を追跡しやすくなる               |
| 12  |      | [JSON Tools](https://marketplace.visualstudio.com/items?itemName=eriklynd.json-tools)                          | JSON の pretty/minify を実行できる                   |
| 13  |      | [Live HTML Previewer](https://marketplace.visualstudio.com/items?itemName=hdg.live-html-previewer)             | HTML をプレビューできる                              |
| 14  |      | [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)                   | リアルタイムにコードを共有して共同作業できる         |
| 15  |      | [Output Colorizer](https://marketplace.visualstudio.com/items?itemName=IBM.output-colorizer)                   | ログに色付けしてくれる                               |
| 16  |      | [Path Autocomplete](https://marketplace.visualstudio.com/items?itemName=ionutvmi.path-autocomplete)            | モジュールのインポートを入力補完してくれる           |
| 17  |      | [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv)                     | CSV のカラムごとに色付けしてくれる                   |
| 18  |      | [XML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml)                                   | XML のタグを入力補完してくれる                       |

# ユーザ設定

インストールした拡張機能の各種設定を有効化しましょう。
次のキーボードのショートカットで Settings を開き、右上のアイコン「Open Settings (JSON)」をクリックします。

- MacOS : command + ,
- Windows : Ctrl + ,

以下の JSON を貼り付けて保存しましょう。

## settings.json

```json
{
  "salesforcedx-vscode-apex.enable-semantic-errors": false,
  "salesforcedx-vscode-apex.enable-sobject-refresh-on-startup": false,
  "salesforcedx-vscode-core.orgBrowser.enabled": true,
  "salesforcedx-vscode-core.retrieve-test-code-coverage": true,
  "salesforcedx-vscode-core.show-cli-success-msg": false,
  "salesforcedx-vscode-core.telemetry.enabled": false,
  "salesforcedx-vscode-lightning.activationMode": "autodetect",
  "salesforcedx-vscode-lightning.showLightningExplorer": true,
  "apexPMD.enableCache": true,
  "apexPMD.commandBufferSize": 64,
  "apexPMD.priorityErrorThreshold": 1,
  "apexPMD.priorityWarnThreshold": 3,
  "apexPMD.rulesets": ["default"],
  "apexPMD.runOnFileOpen": true,
  "apexPMD.runOnFileSave": true,
  "apexPMD.showErrors": true,
  "apexPMD.showStdErr": true,
  "apexPMD.showStdOut": true,
  "editor.fontSize": 14,
  "editor.formatOnSave": true,
  "editor.minimap.enabled": false,
  "editor.mouseWheelZoom": true,
  "editor.renderWhitespace": "all",
  "editor.tabSize": 2,
  "editor.suggestSelection": "first",
  "files.trimTrailingWhitespace": true,
  "git.autofetch": true,
  "git.confirmSync": false,
  "window.zoomLevel": 0,
  "workbench.colorTheme": "Codey Midnight",
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

# Prettier 設定

「VSCodeQuickstart」プロジェクトのルートに既に自動生成されているファイルの中身を以下で置き換えましょう。

## .prettierrc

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

## .prettierignore

```
# List files or directories below to ignore them when running prettier
# More information: https://prettier.io/docs/en/ignore.html
#

**/staticresources/**
.sfdx
```

# ESLint 設定

「VSCodeQuickstart」プロジェクトのルートには存在していないので、次のファイルを新規作成しましょう。

## .eslintrc.json ファイル

```json
{
  "plugins": ["@salesforce/eslint-plugin-aura"],
  "extends": [
    "@salesforce/eslint-config-lwc/recommended",
    "plugin:@salesforce/eslint-plugin-aura/recommended"
  ]
}
```

## .eslintignore ファイル

```
**/lwc/**/*.css
**/lwc/**/*.html
**/lwc/**/*.json
**/lwc/**/*.svg
**/lwc/**/*.xml
.sfdx
```

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Prerequisite)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Java)
:point_right:
