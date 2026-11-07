# Properties

## backdrop-filter

作用域当前元素底下的背景，通常制作毛玻璃磨砂效果，高斯模糊遮罩层

## clip-path

- clip-path: inset/circle/ellipse/polygon/path/rect

## grid

- grid-template: 缩写 grid-template-areas grid-template-rows grid-template-columns
- gird-row: 缩写 grid-row-start grid-row-end
- gird-auto-flow: 控制如何自动布置算法

```css
.wrapper {
  display: grid;
  /* 定义网格轨道 三行三列 */
  grid-template-areas: 
    "header header header"
    "sidebar main main"
    "footer footer footer";
  /* 定义网格轨道的大小 */
  /** fraction */
  /* min-content max-content minmax() */
  grid-template-columns: 180px repeat(2, 1fr); 
  grid-template-rows: 60px 1fr 80px;
  /* 内容超出显示定义的网格轨道，自动创建的轨道的行为 */
  grid-auto-columns: 100px;
  grid-auto-rows: 100px;
  grid-auto-flow: row; /* 自动排序算法工作方式 */
  /* 网格间距 */
  grid-column-gap: 16px;
  grid-row-gap: 16px;
  /* 网格项的行和列网格线开始结束 */
  grid-row: 2 / 4;
  grid-row: 2 / -1;
  grid-column: 1 / span 2;
}
```
