image 元素用于绘制图片

```js
new Painter(canvasContext).draw({
  /** 元素(锚点)的垂直位置 */
  top: 10,  
  /** 元素(锚点)的水平位置 */
  left: 30,
  /** 绘制图片元素 */
  type: "image",
  /** 图片地址 */
  src: "...",
  /** 图片的宽度 */
  width: 200,
  /** 图片的高度 */
  height: "auto",
  /** 图片自适应, 可参考 css 属性 objectFit */
  objectFit: "contain"
});
```

# 示例
- [site](https://mp-painter.xlf-summer.cn/#/pages/image/image)
- [code](https://github.com/xlfsummer/mp-painter/blob/master/example/src/pages/image/image.vue)


tips:
- 图片地址 `src` 支持网络图片地址和使用 `uni.downloadFile` 下载图片后得到的地址, 使用时需要将要绘制的图片域名配置到 downloadFile 域名白名单中
- `objectFit` 的取值目前支持 `"fill"`, `"contain"` 和 `"cover"`
