# 【オプション】 Java の設定

Apex コードの入力補完など、Apex に関する拡張機能を使うためには、Java の Runtime のパスを settings.json の salesforcedx-vscode-apex.java.home に設定する必要があります。
まだ Java をインストールしていない場合は、AdoptOpenJDK をインストールしましょう。

- [手順](https://forcedotcom.github.io/salesforcedx-vscode/articles/getting-started/java-setup)

## settings.json の例

下記のように 1 行追加してください。

### MacOS

```json
{
  (一番下に)
  "salesforcedx-vscode-apex.java.home": "/Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home"
}
```

### Windows

```json
{
  (一番下に)
  "salesforcedx-vscode-apex.java.home": "C:\\Program Files\\AdoptOpenJDK\\jdk-11.0.3.7-hotspot"
}
```

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Extensions)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Node)
:point_right:
