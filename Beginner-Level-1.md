# 初級 Lv. 1

さきほど作成したコンポーネントを修正してみましょう。

# 問題

- コンポーネント名: helloWorld
- lightning-card にヘッダーを追加してください。

  - タイトル: HelloWorld
  - アイコン名: custom:custom14

- 「Hello, World!」の周りに余白を追加してください。

  - 余白: [slds-m-around_medium](https://lightningdesignsystem.com/utilities/margin/#Location-Around)

- 「Hello, World!」の下に入力フォームを追加してください。

  - 利用するタグ: lightning-input
  - ラベル: Name

- 「Hello, World!」の「World」部分を変数にしてください。

  - 変数名: greeting

- 入力フォームに文字列を入力するたびにリアルタイムで画面に文字列が表示されるようにしてください。

  - イベント名: onchange
  - 関数名: changeHandler

![answer_beginner-level-1.png](https://raw.githubusercontent.com/takahitomiyamoto/lwc-basic/master/asset/answer/answer_beginner-level-1.png)

# 解答

- 次のようにコードを修正する。

  > [helloWorld.html](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-1/lwc/helloWorld/helloWorld.html)

  > [helloWorld.js](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-1/lwc/helloWorld/helloWorld.js)

  > [helloWorld.js-meta.xml](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-1/lwc/helloWorld/helloWorld.js-meta.xml)

- ファイルに対して右クリック > 「SFDX: Deploy This Source to Org」をクリックする。
- コマンドパレットから「SFDX: Open Default Org」を実行する。
- アプリケーションランチャー > ホーム をクリックする。
- 期待通りの動きになっていることを確認する。

# 出典

今回の演習問題は、以下のモジュールを題材としています。バッジも獲得できますので、今度ぜひ挑戦してみてください。

- [Hello World Lightning Web コンポーネントの作成](https://trailhead.salesforce.com/ja/content/learn/projects/quick-start-lightning-web-components/create-a-hello-world-lightning-web-component)

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Exercises)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-2)
:point_right:
