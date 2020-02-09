rect 类型用于绘制矩形、圆角矩形甚至圆

```js
new Painter(canvasContext).draw({
  /** 元素(锚点)的垂直位置 */
  top: 10,
  /** 元素(锚点)的水平位置 */
  left: 30,
  /** 绘制矩形元素 */
  type: "rect",
  /** 矩形背景颜色 */
  backgroundColor: "#000",
  /** 矩形的宽度 */
  width: 400,
  /** 矩形的高度 */
  height: 400,
  /** 圆角尺寸 */
  border-radius: 0
});
```
# 示例
- [site](https://mp-painter.xlf-summer.cn/#/pages/rect/rect)
- [code](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/rect/rect.vue)
