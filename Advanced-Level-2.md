# 上級 Lv. 2

## 問題

Spring '20 のリリースで、LWC をローカルサーバで動かすことが可能になりました。正式にはまだベータですが、早速試してみましょう。これまでに開発してきた LWC がローカルサーバで動くかどうか確認してください。

## Hints

> [Lightning Web コンポーネントのローカル開発による生産性の向上 (ベータ)](https://releasenotes.docs.salesforce.com/ja-jp/spring20/release-notes/rn_lwc_local_dev.htm)

## 解答

### プラグインのインストール

```sh
sfdx plugins:install @salesforce/lwc-dev-server
sfdx plugins:update
```

### ローカルサーバの起動

```sh
sfdx force:lightning:lwc:start
```

### ローカルサーバへのアクセス

> http://localhost:3333/

![answer_advanced-level-2.png](https://raw.githubusercontent.com/takahitomiyamoto/lwc-basic/master/asset/answer/answer_advanced-level-2.png)

## Open Questions

- コンポーネントを 1 つずつ見ていくと、データが表示されていないものがあるはずです。原因は何でしょうか。
- コンポーネントを 1 つずつ見ていくと、エラーが発生しているものがあるはずです。原因は何でしょうか。

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Advanced-Level-1)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Advanced-Level-3)
:point_right:
