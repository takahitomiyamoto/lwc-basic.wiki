# 上級 Lv. 3

## 問題

LWC のテストコードを実行してみましょう。Apex コードと違い、JacaScript コードにはテストカバレッジの制約はありませんが、品質のよいコードを書くためにテストコードは重要です。

## Hints

> [Test Lightning Web Components](https://developer.salesforce.com/docs/component-library/documentation/lwc/lwc.testing)

## 解答

### sfdx-lwc-jest のインストール

```sh
npm install --save-dev --save-exact @salesforce/sfdx-lwc-jest
```

### npm script の追加

package.json の scripts に以下のコードを追加しましょう。

```json
{
  ...
  "scripts": {
    ...
    "test:unit:jest": "sfdx-lwc-jest",
    "test:unit:watch": "sfdx-lwc-jest --watch",
    "test:unit:debug": "sfdx-lwc-jest --debug",
    ...
  },
  ...
```

### テスト実行

```sh
npm run test:unit:jest
```

### テスト実行結果の確認

```
# 例
Test Suites: 7 failed, 60 passed, 67 total
Tests:       12 failed, 140 passed, 152 total
```

### エラーを修正する

:construction: 更新中です :construction:

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Advanced-Level-2)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Next-Step)
:point_right:
