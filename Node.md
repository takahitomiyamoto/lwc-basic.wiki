# 【オプション】 Node.js

## インストール

Prettier の一括実行など各種コマンドを実行するために、Node.js をインストールしましょう。
次の URL からインストーラーをダウンロードしてください。基本的に LTS バージョンで十分です。

- [ダウンロード](https://nodejs.org/ja/download/)

インストーラーをダブルクリックし、デフォルトのままインストールを完了させてください。

## 確認

次のコマンドでインストールが正常に完了していることを確認しましょう。
バージョンが表示されれば OK です。

```sh
node -v
npm -v
```

## 設定

いま VS Code で開いている「VSCodeQuickstart」プロジェクトのルートに「package.json」ファイルを新規作成してください。

> [package.json](https://github.com/takahitomiyamoto/lwc-basic/blob/master/package.json)

## モジュールのバージョンアップ

以下のコマンドを実行して、モジュールのバージョンを最新化しましょう。

```sh
npm install --save-dev --save-exact \
@babel/core \
@babel/register \
@prettier/plugin-xml \
@salesforce/eslint-config-lwc \
babel-preset-env \
eslint \
gulp \
gulp-shell \
husky \
lint-staged \
prettier \
prettier-plugin-apex
```

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Java)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Remote-Development)
:point_right:
