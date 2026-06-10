# Properties

## 自定义 CSS 属性遍历

```css
--main-color: #409eff;
```

## accent-color

`<input type="checkbox">` `<input type="radio">` `<input type="range">` 及 `<progress>`

## animation

- animation-composition: replace/add/accumulate
- animation-direction: normal/reverse/alternate/alternate-reverse
- animation-fill-mode: none/forwards/backwards/both
- animation-play-state: paused/running
- animation-timing-function: ease-in-out/linear/steps/cubic-bezier

## backdrop-filter

## caret

- caret-color

## clip

- clip-path: inset/circle/ellipse/polygon/path/rect

## filter

- blur() 模糊度
- drop-shadow() 阴影
- grayscale() 灰度
- sepia() 橙色
- saturate() 饱和度
- contrast() 对比度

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
  grid-template-columns: repeat(3, 1fr); /* fraction min-content max-content minmax() */
  grid-template-rows: 100px;
  /* 内容超出显示定义的网格轨道，自动创建的轨道的行为 */
  grid-auto-columns: 100px;
  grid-auto-rows: 100px;
  grid-auto-flow: row;
  /* 网格间距 */
  grid-column-gap: 16px;
  grid-row-gap: 16px;
  /* 网格项的行和列 */
  grid-row: 2 / 4;
  grid-row: 2 / -1;
  grid-column: 1 / span 2;
}
```

## offset

- offset-anchor
- offset-distance
- offset-path
- offset-position
- offset-rotate
