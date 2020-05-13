# 功能介绍

* 声明式地创建适用于 [uniapp](https://uniapp.dcloud.io/) 的 canvas 海报
* 支持 text / rect / line / text-block / image 等对象绘制
* 支持基于文字宽度的多行文本换行，lineClamp 控制
* 基于 typescript 的友好代码提示
![代码提示](https://raw.githubusercontent.com/wiki/xlfsummer/mp-painter/assets/IntelliSense.gif)
* 支持水平、垂直排列布局和绝对定位
* 会自动将支付宝的绘制尺寸放大两倍，解决其绘制模糊的问题
* 支持 `transform` 及 `clip`
* 支持在原生微信小程序中使用，请参考[微信小程序中使用npm包](https://developers.weixin.qq.com/miniprogram/dev/devtools/npm.html)

# 注意事项
* 目前项目处于早期阶段，API 可能会发生变化，使用时 `package.json` 版本号前务必使用 **~** 作为前缀，而不是 **^**。
* 目前针对微信、支付宝、百度端做了兼容处理，其它端还未调试，有需要可以在 issue 里反馈

# 安装及使用
```
npm install mp-painter --save
```

```html
<template>
    <canvas canvas-id="canvas"></canvas>
</template>
```
```js
import Painter from "mp-painter";

// onReady 中
let painter = new Painter(uni.createCanvasContext("canvas"));
await painter.draw({
    type: "text", // 绘制文本元素
    color: "#fcc", // 文本颜色为 #fcc
    fontSize: 60, //  文字字号为 60rpx
    content: "Hello World" // 绘制的文本内容
});
```

# 示例
- [site](https://mp-painter.xlf-summer.cn/)
- [code](https://github.com/xlfsummer/mp-painter/tree/master/example)
