# `Painter`
`Painter` 是 `mp-painter` 默认导出的类。


## constructor
```js
new Painter(ctx, option)
```
### 参数
参数         |可选|类型                    |备注
-------------|---|------------------------|---
ctx          |否 |`CanvasContext`         | 即 [`uni.createCanvasContext`](https://uniapp.dcloud.io/api/canvas/createCanvasContext) 的返回值
option       |是 |object                  | 可选的配置
option.upx2px|是 |`(upx:number) => number`| 表示 mp-painter 的数字与最后绘制的像素转换规则，默认使用 [`uni.upx2px`](https://github.com/dcloudio/uni-app/blob/94b234c91a9a77b3d4419fd0d85114298ce9709f/src/core/runtime/upx2px.js)

#### `option.upx2px`
默认情况下 upx2px 会使用 `uni.upx2px` (这个 api 官方从文档中移除了)，它会动态计算设备的宽度来设置比例，最后的效果是 draw option 中的 1 表示 1rpx

> 查看相关 [DEMO](https://mp-painter.xlf-summer.cn/#/pages/unit/unit)

### 返回值

Painter 的实例

如果设置：
```js
let option = {
  upx2px: x => 2 * x
}
```
则在 draw option 中的 1 表示 2px

----------------------------------------------------------------------------------------------------

## `Painter.prototype.draw`
用于绘制的方法
```js
painter.draw(option)
```
### 参数

参数   |可选|类型                          
-------|---|------------------------------
option |否 |`BuiltInPainterElementOption`

#### option 

所谓 `BuiltInPainterElementOption` 类型，就是 mp-painter 中定义的任意元素的绘制选项，这个选项上有一些公共的 [属性](https://github.com/xlfsummer/mp-painter/wiki/Element-Option), 每一种元素类型都有这些属性。

可绘制的元素类型及选项格式见详情：
- [container](https://github.com/xlfsummer/mp-painter/wiki/Element-Container)
- [image](https://github.com/xlfsummer/mp-painter/wiki/Element-Image)
- [line](https://github.com/xlfsummer/mp-painter/wiki/Element-Line)
- [rect](https://github.com/xlfsummer/mp-painter/wiki/Element-Rect)
- [text](https://github.com/xlfsummer/mp-painter/wiki/Element-Text)
- [text-block](https://github.com/xlfsummer/mp-painter/wiki/Element-Text-Block)
- clip
  - 还未完善文档，可参考 [DEMO](https://mp-painter.xlf-summer.cn/#/pages/clip/clip) 和 [DEMO源码](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/clip/clip.vue)
- transform
  - 还未完善文档，可参考 [DEMO](https://mp-painter.xlf-summer.cn/#/pages/transform/transform) 和 [DEMO源码](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/transform/transform.vue)

### 返回
`Promise`

当 Promsie resolve 则表示绘制完成
所以 `draw` 可以像下面这样使用
```js
const paitner = new Painter(ctx);

try {
 await painter.draw(option);

 // 程序走到这里表示绘制完成了
 console.log("绘制完成");

} catch(e) {

 // 程序走到这里表示绘制失败了
 console.log("绘制失败, 原因是:", e);

}


```


## `Painter.prototype.layout`

用于测量元素的尺寸
```js
painter.layout(option)
```

### 参数

参数   |可选|类型                          
-------|---|------------------------------
option |否 |`BuiltInPainterElementOption`

### 返回
`Promise<Size>`

返回的 `Size` 不包括元素的 `left` 和 `top`

### 示例

```js

const painter = new Paitner(uni.createCanvasContext("canvas"));

const { width, height } = await painter.layout({
  "type": "text-block",
  "width": 500,
  "content": "npm 的全称是 Node Package Manager，是一个基于 Node.js 的包管理器，创建初衷是让 JavaScript 开发人员能够更容易地分享和重用代码。"
});

// width: 500
// height: 150
```

查看在线 DEMO [相关页面](https://mp-painter.xlf-summer.cn/#/pages/dynamicCanvasSize/dynamicCanvasSize)