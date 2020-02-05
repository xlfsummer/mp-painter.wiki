# 静态定位与绝对定位
每个绘制元素选项都有 `position` 属性，`position` 属性可取 `"static"` 或 `"absolute"`，一般在 container 元素中你才会用到它们，因为只有 container 元素可以包含多个子元素。

## 静态定位的布局方向
container 的 direction 属性表示 contianer 中子元素的排列方向
- 当 `direction` 为 `"vertical"` 时，子元素竖直排列，这是默认值
- 当 `direction` 为 `"horizontal"` 时，子元素水平排列

### 竖直排列
container 的 direction 为 "vertical"，
有子元素 child1 和 child2 并且它们的 `position` 为 `"static"` 时
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓┅┅┅
┃  container             ↑          ┃ ↑
┃                   child1.top      ┃ │
┃                        ↓          ┃ │
┃               ┌────────────────┐  ┃ │
┃← child1.left →│     child1     │  ┃ │
┃               └────────────────┘  ┃ │
┃                         ↑         ┃ H
┃                     child2.top    ┃ │
┃                         ↓         ┃ │
┃                 ┌────────────────┐┃ │
┃←─ child2.left ─→│     child2     │┃ │
┃                 └────────────────┘┃ ↓
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛┅┅┅
┇←─────────────   W  ──────────────→┇
```
其中
- `H` 为 container 的 `hiehgt` 设置为 "auto" 时自动计算出的高度
- `W` 为 container 的 `width` 设置为 "auto" 时自动计算出的宽度

### 水平排列
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓┅┅┅
┃  container        ↑                             ↑        ┃ ↑
┃                   │                        child2.top    ┃ │
┃               child1.top                        ↓        ┃ │
┃                   │                       ┌────────────┐ ┃ H
┃                   ↓                       │   child2   │ ┃ │
┃               ┌────────┐ ←─ child2.left ─→└────────────┘ ┃ │
┃← child1.left →│ child1 │                                 ┃ │
┃               └────────┘                                 ┃ ↓
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛┅┅┅
┇←─────────────────────────   W  ─────────────────────────→┇
其中
- `H` 为 container 的 `hiehgt` 设置为 "auto" 时自动计算出的高度
- `W` 为 container 的 `width` 设置为 "auto" 时自动计算出的宽度
```