line 元素用于绘制实线或虚线

```js
new Painter(canvasContext).draw({
  /** 元素(锚点)的垂直位置 */
  top: 10,  
  /** 元素(锚点)的水平位置 */
  left: 30,
  /** 绘制直线元素 */
  type: "line",
  /** 直线的颜色 */
  color: "#000",
  /** 直线在水平方向上的跨度 */
  dx: 45,
  /** 直线在垂直方向上的跨度 */
  dy: 10,
  /** 直线的宽度 */
  lineWidth: 2,
  /** 虚线的模式 */
  dashPattern: [1, 0]
});
```
# 示例
- [site](https://mp-painter.xlf-summer.cn/#/pages/rect/rect)
- [code](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/rect/rect.vue)
