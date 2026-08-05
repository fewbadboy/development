# Properties

## 自定义 CSS 属性遍历

```css
--main-color: #409eff;
```

## backdrop-filter

作用域当前元素底下的背景，通常制作毛玻璃磨砂效果，高斯模糊遮罩层

## clip-path

- clip-path: inset/circle/ellipse/polygon/path/rect

## filter

作用于当前元素本身(包括背景，文字及子元素)

## grid

- grid-template: 缩写 grid-template-areas grid-template-rows grid-template-columns
- gird-row: 缩写 grid-row-start grid-row-end
- gird-auto-flow: 控制如何自动布置算法

```css
.wrapper {
  display: grid;
  /* 显示网格轨道 */
  grid-template-areas: 
    "a a b"
    "a a b";
  /* 显示网格轨道的大小 */
  /** fraction */
  grid-template-columns: repeat(3, 1fr); /* min-content max-content minmax() */
  grid-template-rows: 100px;
  /* 内容超出显示定义的网格轨道，自动创建的轨道的行为 */
  grid-auto-columns: 100px;
  grid-auto-rows: 100px;
  grid-auto-flow: row; /* 自动排序算法工作方式 */
  /* 网格间距 */
  grid-column-gap: 16px;
  grid-row-gap: 16px;
  /* 网格项的行和列 */
  grid-row: 2 / 4;
  grid-row: 2 / -1;
  grid-column: 1 / span 2;
}
```

## mask

类似 PhotoShop 图层蒙版，透明的地方透明，不透明的地方保留
