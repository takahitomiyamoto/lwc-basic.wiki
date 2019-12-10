# 初級 Lv. 3

さきほど作成したコンポーネントを修正して、データを動的に取得してみましょう。

# 問題

- コンポーネント名: myFirstWebComponent
- 表示している取引先レコードに紐づくすべての取引先責任者レコードを変数として定義してください。

  - 変数名: contacts
  - アノテーション: @wire
  - 利用する Apex

    - メソッド: ContactController クラスの getContacts
    - 引数: @api recordId

- Salesforce のデータベースから異なるオブジェクトのデータを取得するために Apex クラスを書いてください。

  - クラス名: ContactController

    - アノテーション: @AuraEnabled(cacheable=true)
    - 修飾子: public static
    - 戻り値: List<Contact>
    - メソッド名: getContacts
    - 引数: String accountId (取引先 ID)
    - 内容:

      - 引数に指定した取引先 ID に紐づくすべての取引先責任者レコードを取得する。
      - 取得する項目: Id, Name, Title
      - 並び順: Name 昇順

- 既存の取引先にアクセスし、取引先責任者データが動的に取得されることを確認してください。

![answer_beginner-level-3.png](https://raw.githubusercontent.com/takahitomiyamoto/lwc-basic/master/asset/answer/answer_beginner-level-3.png)

# 解答

- 次のようにコードを修正する。

  > [myFirstWebComponent.html](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-3/lwc/myFirstWebComponent/myFirstWebComponent.html)

  > [myFirstWebComponent.js](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-3/lwc/myFirstWebComponent/myFirstWebComponent.js)

  > [myFirstWebComponent.js-meta.xml](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-3/lwc/myFirstWebComponent/myFirstWebComponent.js-meta.xml)

- 次のようにコードを書く。

  > [ContactController.cls](https://github.com/takahitomiyamoto/lwc-basic/blob/master/force-app/main/beginner-level-3/classes/ContactController.cls)

- それぞれのファイルに対して右クリック > 「SFDX: Deploy This Source to Org」をクリックする。
- コマンドパレットから「SFDX: Open Default Org」を実行する。
- アプリケーションランチャー > 取引先 をクリックする。
- いくつか取引先レコードにアクセスする。

  - 例 1: Burlington Textiles Corp of America
  - 例 2: Edge Communications
  - 例 3: Pyramid Construction Inc.

- それぞれの取引先責任者データが表示されていることを確認する。

# Open Questions

myFirstWebComponent.js にて recordId に @api がついています。

1. recordId とは何でしょうか。
1. @api ではなく @track ではいけないのでしょうか。

# Hints

1. recordId を削除してみましょう。何が起こりますか？
1. @api の部分を @track に変えてみましょう。何が起こりますか？

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-2)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Intermediate-Level-1)
:point_right:
