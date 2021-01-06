`text-block` 类型用于绘制多行文本，可以控制行数，多行溢出等。除了自身特有的选项，text-block 还支持 text 支持的所有选项（如 "color", "fontWeight" 等等）。

```js
new Painter(canvasContext).draw({
  /** 元素(锚点)的垂直位置 */
  top: 10,
  /** 元素(锚点)的水平位置 */
  left: 30,
  /** 绘制文本块元素 */
  type: "text-block",
  /** 文本块的颜色 */
  color: "#000",
  /** 文本块的宽度，不能为空 */
  width: 200,
  /** 文本块的高度, 为 "auto" 或数字 */
  height: "auto",
  /** 行高 */
  lineHeight: 45,
  /** 文本最大行数，超过三行即显示省略号 */
  lineClamp: 3
});
```
# 示例
- [site](http://mp-painter.xlf-summer.cn/#/pages/textBlock/textBlock)
- [code](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/textBlock/textBlock.vue)

# tips:
- 不支持手动换行，如果内容中包含换行符，绘制时会被去除