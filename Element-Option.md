ElementOption 是所有元素绘制选项的父接口，所有的元素绘制选项都需要满足此接口

见下表：

属性|类型|默认值|描述
---|----|----|----
type|string|必填|绘制元素的类型
position|`"absolute"` 或 `"static"`| `"static"` |定位为方式，详见 [布局](https://github.com/xlfsummer/mp-painter/wiki/Layout)
left|number|0|元素锚点距左边的距离，详见 [布局](https://github.com/xlfsummer/mp-painter/wiki/Layout)
top|number|0|元素锚点距上边的距离，详见 [布局](https://github.com/xlfsummer/mp-painter/wiki/Layout)
