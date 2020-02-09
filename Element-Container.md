container 元素用于容纳多个子元素，类似 html 中的 `<div/>`
container 的子元素可以为 container

```js
new Painter(canvasContext).draw({
  /** 绘制文本元素 */
  type: "container",
  /** 元素(锚点)的垂直位置 */
  top: 10,
  /** 元素(锚点)的水平位置 */
  left: 30,
  /** 子元素竖直排列 */
  direction: "vertical",
  /** 容器的宽度，固定值 */
  width: 100,
  /** 容器的高度，所有子元素的高度累加后得出 */
  height: "auto",
  /** 子元素的数组 */
  children: []
});
```

# container 尺寸的计算

当选项中的 `width`/`height` 不为 `"auto"` 时则直接使用设定的值作为 container 的 `width`/`height` ，否则根据 container 的子元素自动计算，见 [布局](https://github.com/xlfsummer/mp-painter/wiki/Layout)

# 示例

- [site](https://mp-painter.xlf-summer.cn/#/pages/textBlock/container)
- [code](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/container/container.vue)
