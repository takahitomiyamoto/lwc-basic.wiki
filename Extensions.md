# Salesforce IDE の続き

## VS Code 拡張機能の追加

さきほど VS Code の拡張機能の Salesforce Extension Pack をインストールしましたが、他にも開発に欠かせない拡張機能が豊富に存在します。
ぜひインストールしましょう。

| No. | 必須 | 名前                                                                                                           | オススメポイント                        |
| :-- | :--: | :------------------------------------------------------------------------------------------------------------- | :-------------------------------------- |
| 1   |  Y   | [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer) | 括弧のペアを色付きで把握できる          |
| 2   |  Y   | [Codey Midnight](https://marketplace.visualstudio.com/items?itemName=salesforce.codey-midnight)                | Salesforce 開発にぴったりのダークテーマ |
| 3   |  Y   | [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)        | コードを綺麗に整形してくれる            |
| 4   |  Y   | [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)              | 余分なスペースを削除してくれる          |
| 5   |  Y   | Whitespace+                                                                                                    |                                         |
| 6   |  Y   | XML                                                                                                            |                                         |
| 7   |      | [Codey High Noon](https://marketplace.visualstudio.com/items?itemName=salesforce.codey-high-noon)              | Salesforce 開発にぴったりのライトテーマ |
| 8   |      | GitHistory                                                                                                     |                                         |
| 9   |      | GitHub Pull Requests                                                                                           |                                         |
| 10  |      | Git Lens                                                                                                       |                                         |
| 11  |      | JSON Tools                                                                                                     |                                         |
| 12  |      | Live HTML Previewer                                                                                            |                                         |
| 13  |      | Live Share                                                                                                     |                                         |
| 14  |      | Path Autocomplete                                                                                              | モジュールをインポートする際に便利      |
| 15  |      | Rainbow CSV                                                                                                    |                                         |
| 16  |      | Todo Tree                                                                                                      | TODO コメントを一覧化できる             |

### Whitespace+ の設定

```json
{
  "mode": "trailing",
  "autoStart": true,
  "refreshRate": 100,
  "elements": [
    {
      "name": "space",
      "enabled": true,
      "pattern": "\\s",
      "style": {
        "borderWidth": "1px",
        "borderRadius": "2px",
        "borderStyle": "solid",
        "light": {
          "backgroundColor": "rgba(58, 70, 101, 0.3)",
          "borderColor": "rgba(58, 70, 101, 0.4)"
        },
        "dark": {
          "backgroundColor": "rgba(117, 141, 203, 0.3)",
          "borderColor": "rgba(117, 141, 203, 0.4)"
        }
      }
    },
    {
      "name": "tab",
      "enabled": true,
      "pattern": "\\t",
      "style": {
        "borderWidth": "1px",
        "borderRadius": "2px",
        "borderStyle": "solid",
        "light": {
          "backgroundColor": "rgba(170, 53, 53, 0.3)",
          "borderColor": "rgba(170, 53, 53, 0.4)"
        },
        "dark": {
          "backgroundColor": "rgba(223, 97, 97, 0.3)",
          "borderColor": "rgba(223, 97, 97, 0.4)"
        }
      }
    },
    {
      "name": "newline",
      "enabled": true,
      "pattern": "\\n",
      "style": {
        "borderWidth": "1px",
        "borderRadius": "2px",
        "borderStyle": "solid",
        "light": {
          "borderColor": "rgba(38, 150, 38, 0.3)"
        },
        "dark": {
          "borderColor": "rgba(85, 215, 85, 0.4)"
        }
      }
    },
    {
      "name": "trailing",
      "enabled": "unlessCursorAtEndOfPattern",
      "pattern": "[^\\S\\r\\n]+$",
      "style": {
        "borderWidth": "1px",
        "borderRadius": "2px",
        "borderStyle": "solid",
        "light": {
          "backgroundColor": "rgba(58, 70, 101, 0.3)",
          "borderColor": "rgba(58, 70, 101, 0.4)"
        },
        "dark": {
          "backgroundColor": "rgba(117, 141, 203, 0.3)",
          "borderColor": "rgba(117, 141, 203, 0.4)"
        }
      }
    }
  ]
}
```

---

<--
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/Prerequisite)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Java)
-->
