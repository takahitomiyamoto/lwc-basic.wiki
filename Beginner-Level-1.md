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

# 演習問題

- https://trailhead.salesforce.com/ja/content/learn/projects/set-up-your-lightning-web-components-developer-tools/create-a-lightning-web-component
  - myFirstWebComponent

# 出典

- [Hello World Lightning Web コンポーネントの作成](https://trailhead.salesforce.com/ja/content/learn/projects/quick-start-lightning-web-components/create-a-hello-world-lightning-web-component)

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/lwc-basic/wiki/Exercises)
|
[次に進む](https://github.com/takahitomiyamoto/lwc-basic/wiki/Beginner-Level-2)
:point_right:
