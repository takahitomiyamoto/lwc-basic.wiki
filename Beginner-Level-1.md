# 初級 Lv. 1

さきほど作成したコンポーネントを修正して、

# 問題

- hello.html を次のように修正する。

## helloWorld.html

```html
<template>
  <lightning-card title="HelloWorld" icon-name="custom:custom14">
    <div class="slds-m-around_medium">
      <p>Hello, {greeting}!</p>
      <lightning-input
        label="Name"
        value="{greeting}"
        onchange="{changeHandler}"
      ></lightning-input>
    </div>
  </lightning-card>
</template>
```

# 出典

https://trailhead.salesforce.com/ja/content/learn/projects/quick-start-lightning-web-components/create-a-hello-world-lightning-web-component

---

<--
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Remote-Development)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Exercises)
-->
