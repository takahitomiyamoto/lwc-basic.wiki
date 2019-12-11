# 中級 Lv. 1

LWC のサンプルアプリの最高傑作といっても過言ではない「Recipes」について理解しましょう。

# 問題

Recipes を Trailhead Playground へインストールして、気になったコンポーネントを触ってみましょう。

> https://trailhead.salesforce.com/sample-gallery

# 解答

## ダウンロード準備

わかりやすい場所に trailheadapps フォルダを作成し、そこへ移動しましょう。

```sh
# 例
mkdir /Users/xxxxx/Documents/github/trailheadapps
cd /Users/xxxxx/Documents/github/trailheadapps
```

## ダウンロード

GitHub からリポジトリをクローンします。

```sh
git clone https://github.com/trailheadapps/lwc-recipes.git
```

### Git がない場合

もしも Git をインストールしていなくてこのコマンドを実行できない場合は、次のリンクから zip ファイルをダウンロードしてください。

> https://github.com/trailheadapps/lwc-recipes/archive/master.zip

ダウンロードした zip ファイルを解凍し、中身の lwc-recipes-master フォルダをまるごとコピーして trailheadapps フォルダ配下にペーストします。
フォルダ名の lwc-recipes-master は lwc-recipes に変更しておいてください。

## デプロイ

資源をデプロイし、アプリにアクセスするための権限セットを割り当て、テストデータをインポートしましょう。

```sh
cd lwc-recipes
sfdx force:source:deploy -p force-app -u <Trailhead Playground のエイリアス名>
sfdx force:user:permset:assign -n recipes
sfdx force:data:tree:import --plan ./data/data-plan.json
```

## 動作確認

Trailhead Playground にアクセスして、LWC Recipes アプリにアクセスできることを確認しましょう。

```sh
sfdx force:org:open -u <Trailhead Playground のエイリアス名>
```

左上のアプリケーションランチャーの LWC アプリをクリックします。

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-3)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Intermediate-Level-2)
:point_right:
