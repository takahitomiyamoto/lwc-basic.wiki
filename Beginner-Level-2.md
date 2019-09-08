# 初級 Lv. 2

複数件のデータをループで処理して表示できるコンポーネントを作成してみましょう。

# 問題

- コンポーネント名: myFirstWebComponent
- lightning-card にヘッダーを追加してください。
  - タイトル: ContactInformation
  - アイコン名: custom:custom14
- 次のデータを配列で定義してください。
  - レコード変数: contacts

| Id  | Name          | Title             |
| :-- | :------------ | :---------------- |
| 1   | Amy Taylor    | VP of Engineering |
| 2   | Michael Jones | VP of Sales       |
| 3   | Jennifer Wu   | CEO               |

- 反復処理で表示させてください。周りに余白も追加してください。
  - 余白: [slds-m-around_medium](https://lightningdesignsystem.com/utilities/margin/#Location-Around)
- 表示例:

```csv
Amy Taylor, VP of Engineering
Michael Jones, VP of Sales
Jennifer Wu, CEO
```

- 取引先レコードを新規作成し、そのレコードページの右上に配置してください。
  - 取引先名: Component Developers

* 「Hello, World!」の下に入力フォームを追加してください。
  - 利用するタグ: lightning-input
  - ラベル: Name
* 「Hello, World!」の「World」部分を変数にしてください。
  - 変数名: greeting
* 入力フォームに文字列を入力するたびにリアルタイムで画面に文字列が表示されるようにしてください。
  - イベント名: onchange
  - 関数名: changeHandler

![answer_beginner-level-2.png](https://raw.githubusercontent.com/takahitomiyamoto/lwc-basic/master/asset/answer/answer_beginner-level-2.png)

# 解答

- force-app > main > default > lwc フォルダを右クリックする。
- 「SFDX: Create Lightning Web Component」をクリックする。
- 名前として「myFirstWebComponent」を入力して Enter を押下する。
- 格納場所として「force-app/main/default/lwc」を選択して Enter を押下する。
- 次のコードを書く。

  > [myFirstWebComponent.html](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-2/lwc/myFirstWebComponent/myFirstWebComponent.html)

  > [myFirstWebComponent.js](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-2/lwc/myFirstWebComponent/myFirstWebComponent.js)

  > [myFirstWebComponent.js-meta.xml](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-2/lwc/myFirstWebComponent/myFirstWebComponentΩ.js-meta.xml)

- ファイル内で右クリック > 「SFDX: Deploy This Source to Org」をクリックする。
- コマンドパレットから「SFDX: Open Default Org」を実行する。
- アプリケーションランチャー > 取引先 をクリックする。
- 「新規」をクリックする。
- データを入力して「保存」をクリックする。
  - 取引先名: Component Developers
- 歯車アイコン > 編集ページ をクリックする。
- 左のペインから「myFirstWebComponent」を右上にドラッグする。
- 「保存」 > 「有効化」 > 「組織のデフォルトとして割り当て」 をクリックする。
- デフォルトのまま「次へ」 > 「保存」をクリックする。
- 「戻る」をクリックする。
- 右上に「ContactInformation」が表示されていることを確認する。

# Open Questions

myFirstWebComponent.js にて contacts に @track がついています。

1. 仮に @track を外しても特に問題なく動作します。なぜでしょうか？
1. 今回はあえて @track がついています。なぜだと思いますか？

# 出典

今回の演習問題は、以下のモジュールを題材としています。バッジも獲得できますので、ぜひ挑戦してみてください。

- [Lightning Web コンポーネントを作成する](https://trailhead.salesforce.com/ja/content/learn/projects/set-up-your-lightning-web-components-developer-tools/create-a-lightning-web-component)

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-1)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-3)
:point_right:
